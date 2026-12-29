# Install reverse proxies

## Configure your DNS for ACME DNS challenge for internal services

(taken from https://github.com/caddy-dns/acmedns)

1. Register with an ACME-DNS server. For testing purposes, http://auth.acme-dns.io can be used, self-hosting is encouraged.  
```bash
ACME_SERVER="https://auth.acme-dns.io"
curl -X POST $ACME_SERVER/register | tee /dev/stderr | jq "{username, password, subdomain} + {server_url: \"$ACME_SERVER\"}" | sudo install -D -m 600 /dev/stdin /etc/local-caddy/conf/acme-dns-credentials.json
```
2. Create a DNS CNAME record that points from _acme-challenge.your-domain-for-the-local-services.example.com to the fulldomain from the registration response.

## Install reverse proxy for internal services

Install a caddyserver acting as reverse-proxy with automatic https for services exposed on the local network.

```sh
sudo docker network create --driver bridge --internal --opt com.docker.network.bridge.name=local-caddy local-caddy # persistent network others can attach to

# firewall rules
sudo install -m 600 ./resources/nftables/30-local-caddy.rules /etc/inet-filter.rules.d
sudo systemctl reload nftables

sudo install -D -t /etc/local-caddy ./resources/caddy/compose.yaml
sudo install -D -t /etc/local-caddy/conf ./resources/caddy/Caddyfile
sudo install -d /etc/local-caddy/conf/sites-enabled
sudo install -m 644 ./resources/services/local-caddy.service /etc/systemd/system
sudo systemctl daemon-reload
sudo systemctl enable --now local-caddy
```

## Install reverse proxy for public services

In order to be able to expose additional services on the same IP and to configure some settings for TLS certificates, add a custom caddy reverse proxy at the WAN ingress:

```bash
# Install and adapt the compose file
sudo install -D -t /etc/external-reverse-proxy ./resources/external-reverse-proxy/compose.yaml
sudo install -D -t /etc/external-reverse-proxy/conf ./resources/external-reverse-proxy/Caddyfile
sudo install -d /etc/external-reverse-proxy/conf/sites-enabled

read -rp "Enter the parent interface for your DMZ VLAN, with the VLAN tag appended after a dot, e.g. brlocal.10: " DMZ_PARENT_INTERFACE
sudo yq -i ".networks.dmz.driver_opts.parent = \"${DMZ_PARENT_INTERFACE}\"" "/etc/external-reverse-proxy/compose.yaml"

# Add all networks (IPv4 and IPv6, if available) and addreses to the dmz network and reverse proxy
while true; do
  read -rp "Enter a network CIDR for your DMZ network, e.g. 192.168.2.0/24 or 1f97:1bc1:e360:0195::/64 (empty to finish): " subnet
  [[ -z "$subnet" ]] && break

  gw_default="$(python3 -c "import ipaddress,sys; print(ipaddress.ip_network(sys.argv[1]).network_address + 1)" "$subnet")"
  read -rp "  Gateway (press enter for default: $gw_default): " gateway
  gateway="${gateway:-$gw_default}"

  sudo yq -i ".networks.dmz.ipam.config += [{\"subnet\": \"${subnet}\", \"gateway\": \"${gateway}\"}]" "/etc/external-reverse-proxy/compose.yaml"

  read -rp "  Enter the IP of your reverse proxy on the same network, e.g. 192.168.2.10 or 1f97:1bc1:e360:0195::4 (Enter to skip): " ip
  if [[ -n "$ip" ]]; then
    if [[ "$ip" == *:* ]]; then
      sudo yq -i ".services.caddy.networks.dmz.ipv6_address = \"$ip\"" "/etc/external-reverse-proxy/compose.yaml"
    else
      sudo yq -i ".services.caddy.networks.dmz.ipv4_address = \"$ip\"" "/etc/external-reverse-proxy/compose.yaml"
    fi
  fi
done

sudo docker network create --driver bridge --internal --opt com.docker.network.bridge.name=extreverseproxy external-reverse-proxy # persistent network others can attach to

# firewall rules
sudo install -m 600 ./resources/nftables/31-external-reverse-proxy.rules /etc/inet-filter.rules.d
sudo systemctl reload nftables

sudo install -m 644 ./resources/services/external-reverse-proxy.service /etc/systemd/system
sudo systemctl daemon-reload
# Do not yet start the reverse proxy, since there are no sites available yet
```
