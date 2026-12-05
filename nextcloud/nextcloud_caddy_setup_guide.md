# Nextcloud Snap & Caddy Reverse Proxy Setup Guide (Ubuntu Server 26.04.1 LTS)

This document records the complete configuration used to expose a Nextcloud Snap installation over the internet with
automatic HTTPS via Caddy and DuckDNS, while maintaining local network (LAN) access, plus optional configurations for
external drive storage and Nextcloud Office (Collabora Online).

## Architecture Overview

| Component               | Configuration / Value                       | Role                                                                      | 
|-------------------------|---------------------------------------------|---------------------------------------------------------------------------| 
| **OS**                  | Ubuntu Server 26                            | Host operating system                                                     | 
| **Server LAN IP**       | `192.168.0.200` (`enp7s0`)                  | Primary Ethernet interface (`wlo1` / `192.168.0.201` unused)              | 
| **Domain**              | `carmelo-cloud.duckdns.org`                 | Public Dynamic DNS pointing to the router's public WAN IP                 | 
| **Reverse Proxy**       | Caddy (`80/tcp`, `443/tcp`)                 | Handles automatic Let's Encrypt TLS certificates and forwards traffic     | 
| **Nextcloud Snap**      | Ports `8080/tcp` (HTTP), `8443/tcp` (HTTPS) | Application server running behind Caddy                                   |
| **Collabora CODE**      | Docker on `127.0.0.1:9980`                  | Standalone Collabora Online server for Nextcloud Office (`richdocuments`) |
| **Optional Data Drive** | `/mnt/storage/nextcloud-data`               | External storage path compatible with Snap AppArmor (`removable-media`)   | 

## 1. Public IP & DNS Resolution Checks

Before configuring external access, verify your current public IPv4 address and confirm that your DuckDNS domain resolves properly.

### Your Current Public IP Address (If You Don't Know It)
On Ubuntu Server 26, run a quick lookup command in your terminal:

```bash
curl -4 ifconfig.me
```

* **Verification:** The terminal prints a standard IPv4 address (for example, `203.0.113.45`) rather than a private LAN
address like `192.168.x.x` or `10.x.x.x`.

### Check DNS Resolution With Built-In `getent`
No package installation is needed. Run:

```bash
getent ahosts carmelo-cloud.duckdns.org
```

* **Verification:** One or more IP addresses appear next to `carmelo-cloud.duckdns.org`. If nothing prints, your DuckDNS
domain does not have an active IP record yet or DNS has not propagated.

## 2. Router Port Forwarding & Inbound Firewall

Configure the router's inbound firewall / port-forwarding rules to direct external HTTP and HTTPS traffic to the Ubuntu
Server:

* **Source IPv4 start address:** `0.0.0.0`
* **Source IPv4 finish address:** `0.0.0.0`
* **Destination IPv4 address:** `192.168.0.200`
* **Forwarded Services / Ports:**
  * TCP `80` (HTTP) — **ALLOW**
  * TCP `443` (HTTPS) — **ALLOW**

## 3. Ubuntu Host Firewall (`ufw`)

Install `ufw` (Uncomplicated Firewall) and permit SSH, Caddy web ports (`80`, `443`), and Nextcloud Snap's direct local
ports (`8080`, `8443`):

```bash
sudo apt update && sudo apt install -y ufw
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 8080/tcp
sudo ufw allow 8443/tcp
sudo ufw enable
```

Verify active firewall rules:

```bash
sudo ufw status
```

## 4. Nextcloud Snap Port & Trusted Domain Configuration

Shift Nextcloud Snap off port `80` and `443` onto `8080` for HTTP and `8443` for HTTPS, so Caddy can bind to ports `80`
and `443`. Then, configure trusted domains, reverse proxy parameters, and overwrite URLs via `nextcloud.occ`:

```bash
# Move Nextcloud Snap to ports 8080 (HTTP) and 8443 (HTTPS)
sudo snap set nextcloud ports.http=8080 ports.https=8443

# Add public domain to trusted_domains
sudo nextcloud.occ config:system:set trusted_domains 1 --value="carmelo-cloud.duckdns.org"

# Configure reverse proxy and public HTTPS URL generation
sudo nextcloud.occ config:system:set trusted_proxies 0 --value="127.0.0.1"
sudo nextcloud.occ config:system:set overwrite.cli.url --value="https://carmelo-cloud.duckdns.org"
sudo nextcloud.occ config:system:set overwriteprotocol --value="https"
```

Verify that the local LAN IP `192.168.0.200` is listed in `trusted_domains`:
```bash
sudo nextcloud.occ config:system:get trusted_domains
```
Add it if it's not already there:
```bash
# Add local LAN IP to trusted_domains
sudo nextcloud.occ config:system:set trusted_domains 2 --value="192.168.0.200"
```

Run the below command, so Nextcloud Snap generates the self-signed certificate and restarts Apache to listen on 8443.
```bash
sudo nextcloud.enable-https self-signed
```
* **Verification**: `ss -tlnp | grep 8443` shows Nextcloud's Apache listening on *:8443.

## 5. Nextcloud Office (`richdocuments`) & Collabora Online Fix

Nextcloud Snap's strict confinement prevents the built-in Collabora AppImage (`richdocumentscode`) from launching
(`Socket proxy error: Error: no_fontconfig`), and unconfigured `wopi_url` defaults (`http://192.168.0.200/...`) trigger
`404 Not Found` discovery errors because Nextcloud Snap listens on port `8080` behind Caddy.

To enable browser-based document editing cleanly, disable `richdocumentscode`, run Collabora Online (CODE) in a
standalone Docker container on `127.0.0.1:9980`, and route Collabora's endpoints through Caddy in the next step.

### Disable Built-In `richdocumentscode` and Start Collabora CODE in Docker

```bash
# Disable the incompatible Snap built-in CODE AppImage
sudo nextcloud.occ app:disable richdocumentscode

# Install Docker if not already installed, then run Collabora CODE bound to localhost
sudo apt update && sudo apt install -y docker.io
sudo docker run -d --name collabora --restart always \
  -p 127.0.0.1:9980:9980 \
  -e "aliasgroup1=https://carmelo-cloud\\.duckdns\\.org:443" \
  -e "extra_params=--o:ssl.enable=false --o:ssl.termination=true" \
  collabora/code
```

### Configure `richdocuments` WOPI URLs

Set both `wopi_url` and `public_wopi_url` to your HTTPS domain root:

```bash
sudo nextcloud.occ config:app:set richdocuments wopi_url --value="https://carmelo-cloud.duckdns.org"
sudo nextcloud.occ config:app:set richdocuments public_wopi_url --value="https://carmelo-cloud.duckdns.org"
```


## 6. Caddy Installation & Reverse Proxy Configuration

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

### Configure `/etc/caddy/Caddyfile` and Reload Caddy

Set `/etc/caddy/Caddyfile` to reverse-proxy `carmelo-cloud.duckdns.org` to Collabora on `127.0.0.1:9980` and Nextcloud
Snap on `127.0.0.1:8080`:

```caddyfile
carmelo-cloud.duckdns.org {
    @collabora path /browser/* /hosting/* /cool/*
    reverse_proxy @collabora 127.0.0.1:9980

    reverse_proxy 127.0.0.1:8080
}
```
Validate and reload Caddy so the new routes take effect:
```bash
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```

## 7. Restart Nextcloud and Richdocuments

Restart Nextcloud with:
```bash
sudo snap restart nextcloud
sudo nextcloud.occ maintenance:mode --off
```

Activate `richdocuments` with:
```bash
sudo nextcloud.occ richdocuments:activate-config
```
* **Verification:** `richdocuments:activate-config` confirms `/hosting/discovery` and `/hosting/capabilities` succeed
and detects the Collabora Online Development Edition server without `404` or `500` errors.


## 8. Optional: Move Nextcloud Data Directory to an External Drive (`/mnt/storage`)

Nextcloud Snap's `removable-media` interface allows access under `/mnt` (rather than top-level `/storage`, which
AppArmor blocks). Use `/mnt/storage/nextcloud-data` so Nextcloud Snap can read and write your external drive without
AppArmor denials.

### Mount or Move the Drive to `/mnt/storage` and Persist in `/etc/fstab`

```bash
sudo snap stop nextcloud
sudo mkdir -p /mnt/storage/nextcloud-data
sudo mount /dev/mapper/vg1-lv--0 /mnt/storage
```

Update `/etc/fstab` so the drive mounts at `/mnt/storage` across reboots, then test:

```bash
sudo umount /mnt/storage && sudo mount -a
findmnt /mnt/storage
```

### Copy Existing Nextcloud Data, Create `.ncdata`, and Set Permissions

```bash
sudo cp -a /var/snap/nextcloud/common/nextcloud/data/. /mnt/storage/nextcloud-data/
printf '# Nextcloud data directory\n' | sudo tee /mnt/storage/nextcloud-data/.ncdata
sudo chown -R root:root /mnt/storage/nextcloud-data
sudo chmod -R 0770 /mnt/storage/nextcloud-data
sudo chmod 0660 /mnt/storage/nextcloud-data/.ncdata
```

### Connect `removable-media`, Update `datadirectory`, and Start Nextcloud

```bash
sudo snap connect nextcloud:removable-media
sudo snap start nextcloud
sudo nextcloud.occ config:system:set datadirectory --value="/mnt/storage/nextcloud-data"
```

Verify the value of `datadirectory` has been updated correctly:
```bash
sudo nextcloud.occ config:system:get datadirectory
```

If `nextcloud.occ` fails because `config.php` still references an old or blocked data path, stop Nextcloud (`sudo snap
stop nextcloud`), edit `'datadirectory' => '/mnt/storage/nextcloud-data',` directly in
`/var/snap/nextcloud/current/nextcloud/config/config.php`, restart Nextcloud (`sudo snap start nextcloud`), and turn off
maintenance mode if active:
```bash
sudo snap restart nextcloud
sudo nextcloud.occ maintenance:mode --off
```

### Optional Cleanup of Old Local Data Directory

Once you verify that Nextcloud loads cleanly and your files are intact under `/mnt/storage/nextcloud-data`, you can
remove everything inside `/var/snap/nextcloud/common/nextcloud/data` while keeping the `data` folder itself:

```bash
sudo find /var/snap/nextcloud/common/nextcloud/data -mindepth 1 -maxdepth 1 -exec rm -rf -- {} +
ls -la /var/snap/nextcloud/common/nextcloud/data
```

## 9. Working Access Endpoints

* **Remote & Local HTTPS (Primary):** `https://carmelo-cloud.duckdns.org` (valid Let's Encrypt certificate;
`http://carmelo-cloud.duckdns.org` automatically redirects to HTTPS)
* **Direct Local LAN HTTPS:** `https://192.168.0.200:8443`
