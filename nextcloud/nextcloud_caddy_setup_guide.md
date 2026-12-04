# Nextcloud Snap & Caddy Reverse Proxy Setup Guide (Ubuntu Server 26)

This document records the complete configuration used to expose a Nextcloud Snap installation over the internet with automatic HTTPS via Caddy and DuckDNS, while maintaining local network (LAN) access.

## Architecture Overview

| Component | Configuration / Value | Role | 
| ----- | ----- | ----- | 
| **OS** | Ubuntu Server 26 | Host operating system | 
| **Server LAN IP** | `192.168.0.200` (`enp7s0`) | Primary Ethernet interface (`wlo1` / `192.168.0.201` unused) | 
| **Domain** | `carmelo-cloud.duckdns.org` | Public Dynamic DNS pointing to the router's public WAN IP | 
| **Reverse Proxy** | Caddy (`80/tcp`, `443/tcp`) | Handles automatic Let's Encrypt TLS certificates and forwards traffic | 
| **Nextcloud Snap** | Ports `8080/tcp` (HTTP), `8443/tcp` (HTTPS) | Application server running behind Caddy | 

## 1. Public IP & DNS Resolution Checks

Before configuring external access, verify your current public IPv4 address and confirm that your DuckDNS domain resolves properly.

### Your Current Public IP Address (If You Don't Know It)
On Ubuntu Server 26, run a quick lookup command in your terminal:

```bash
curl -4 ifconfig.me
```

* **Verification:** The terminal prints a standard IPv4 address (for example, `203.0.113.45`) rather than a private LAN address like `192.168.x.x` or `10.x.x.x`.

### Check DNS Resolution With Built-In `getent`
No package install is needed. Run:

```bash
getent ahosts carmelo-cloud.duckdns.org
```

* **Verification:** One or more IP addresses appear next to `carmelo-cloud.duckdns.org`. If nothing prints, your DuckDNS domain does not have an active IP record yet or DNS has not propagated.

## 2. Router Port Forwarding & Inbound Firewall

Configure the router's inbound firewall / port-forwarding rules to direct external HTTP and HTTPS traffic to the Ubuntu Server:

* **Source IPv4 start address:** `0.0.0.0`

* **Source IPv4 finish address:** `0.0.0.0`

* **Destination IPv4 address:** `192.168.0.200`

* **Forwarded Services / Ports:**

  * TCP `80` (HTTP) — **ALLOW**

  * TCP `443` (HTTPS) — **ALLOW**

## 3. Ubuntu Host Firewall (`ufw`)

Install `ufw` (Uncomplicated Firewall) and permit SSH, Caddy web ports (`80`, `443`), and Nextcloud Snap's direct local HTTP port (`8080`):

```bash
sudo apt update && sudo apt install -y ufw
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 8080/tcp
sudo ufw enable
```

Verify active firewall rules:

```bash
sudo ufw status
```

## 4. Nextcloud Snap Port & Trusted Domain Configuration

Shift Nextcloud Snap off port `80` onto `8080` (and `8443` for HTTPS) so Caddy can bind to ports `80` and `443`. Then configure trusted domains and reverse proxy parameters via `nextcloud.occ`:

```bash
# Move Nextcloud Snap to ports 8080 (HTTP) and 8443 (HTTPS)
sudo snap set nextcloud ports.http=8080 ports.https=8443

# Add public domain and local LAN IP to trusted_domains
sudo nextcloud.occ config:system:set trusted_domains 1 --value=carmelo-cloud.duckdns.org
sudo nextcloud.occ config:system:set trusted_domains 2 --value=192.168.0.200

# Configure reverse proxy awareness (leaving overwriteprotocol unset so local HTTP works)
sudo nextcloud.occ config:system:set overwrite.cli.url --value="https://carmelo-cloud.duckdns.org"
sudo nextcloud.occ config:system:set trusted_proxies 0 --value="127.0.0.1"
sudo nextcloud.occ config:system:delete overwriteprotocol
```

## 5. Caddy Installation & Reverse Proxy Configuration

### Install Official Caddy Stable Repository & Package

```bash
sudo apt update
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo chmod o+r /usr/share/keyrings/caddy-stable-archive-keyring.gpg
sudo chmod o+r /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install -y caddy
```

### Configure `/etc/caddy/Caddyfile`

Set `/etc/caddy/Caddyfile` to reverse-proxy `carmelo-cloud.duckdns.org` to Nextcloud Snap on `127.0.0.1:8080`:

```caddyfile
carmelo-cloud.duckdns.org {
    reverse_proxy 127.0.0.1:8080
}
```

### Validate & Reload Caddy

```bash
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```

## 6. Working Access Endpoints

* **Remote & Local HTTPS (Primary):** `https://carmelo-cloud.duckdns.org` (valid Let's Encrypt certificate; `http://carmelo-cloud.duckdns.org` automatically redirects to HTTPS)

* **Direct Local LAN HTTP:** `http://192.168.0.200:8080`