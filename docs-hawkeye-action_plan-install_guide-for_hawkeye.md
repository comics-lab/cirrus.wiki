# Hawkeye: Headless DNS, Ad Blocking, and Tailscale Plan

**Status:** Draft implementation guide  
**Target host:** Hawkeye, Raspberry Pi 4 Model B Rev 1.5, 8 GB RAM, 4 cores  
**Hardware record:** `docs/hawkeye-inxi-full_0676.txt`

## Purpose

Rebuild Hawkeye as an always-on network utility host providing Docker, AdGuard Home,
Tailscale, and optionally TSDProxy. Hawkeye is not initially a LAN gateway, DHCP
server, or general-purpose Tailscale exit node.

## Design decisions

### AdGuard Home instead of Pi-hole

AdGuard Home can fully replace Pi-hole for this role. Use one DNS filtering product,
not both. This guide selects AdGuard Home because it provides DNS filtering, upstream
DNS configuration, local DNS rewrites, and one administration interface. Pi-hole
remains a valid alternative, but switching between them should be deliberate.

### TSDProxy is optional

TSDProxy is not required for AdGuard Home or Tailscale. Install it only after the
base services work. It is community-maintained, not an official Tailscale component,
and requires Docker API access to discover labeled containers.

The first deployment should expose only local Hawkeye containers. Do not publish an
unauthenticated Docker API on the LAN for remote discovery of Zima or any other host.

## Prerequisites

- Confirm that any data on Hawkeye's current 1 TB USB drive is backed up or disposable.
- Choose the hostname, such as `hawkeye`.
- Create a router DHCP reservation for Hawkeye.
- Record the real LAN subnet. Examples use `192.168.1.0/24` only as a placeholder.
- Decide whether Hawkeye boots from the SD card or USB disk.

After installation, verify the root disk before changing partitions:

```bash
lsblk -f
findmnt /
```

## Phase 1: Minimal 64-bit operating system

Use a supported 64-bit headless Debian-based installation. Raspberry Pi OS Lite
64-bit is the least surprising baseline; Debian 64-bit or Armbian 64-bit can also
work if that is the chosen host standard.

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y ca-certificates curl git jq vim-tiny unattended-upgrades ufw
sudo reboot
```

Keep SSH key-only access as the target. Do not disable the only working SSH session
until a second session authenticates successfully.

## Phase 2: Docker Engine

Use Docker's official Debian repository. Do not use the convenience installer for
this long-lived host; Docker documents that script as intended for testing and
development environments.

```bash
sudo apt remove -y docker.io docker-compose docker-doc docker-compose-v2 podman-docker containerd runc
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo \"$VERSION_CODENAME\") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

Log out and back in, then verify:

```bash
docker version
docker compose version
sudo docker run --rm hello-world
```

Docker-published ports can bypass uncomplicated firewall expectations. Treat every
published port as an explicit exposure and review Docker's `DOCKER-USER` firewall
guidance before relying on UFW alone.

## Phase 3: Tailscale

Install Tailscale using its official Linux instructions. Connect interactively so
that no authentication key enters shell history or a tracked file.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --accept-dns=false
tailscale ip -4
tailscale status
```

`--accept-dns=false` prevents Hawkeye from replacing its own DNS configuration
with tailnet DNS while Hawkeye is being prepared as a DNS server. Do not enable IP
forwarding or advertise a subnet route yet.

## Phase 4: AdGuard Home

Create the stack:

```bash
sudo install -d -m 0755 /opt/hawkeye/adguard/{work,conf}
sudo chown -R "$USER":"$USER" /opt/hawkeye
cd /opt/hawkeye
```

Create `/opt/hawkeye/docker-compose.yml`:

```yaml
services:
  adguardhome:
    image: adguard/adguardhome:latest
    container_name: adguardhome
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "3000:3000/tcp"
      - "8080:80/tcp"
    volumes:
      - ./adguard/work:/opt/adguardhome/work
      - ./adguard/conf:/opt/adguardhome/conf
```

Check for existing listeners and start it:

```bash
sudo ss -lntup | grep -E '(:53|:3000|:8080)' || true
docker compose up -d
docker compose ps
docker compose logs --tail=100 adguardhome
```

Open `http://<HAWKEYE-LAN-IP>:3000` for the first-run wizard. Keep the admin
interface on container port 80, reached through host port 8080. Do not enable
AdGuard DHCP yet.

Test DNS directly before changing the router:

```bash
dig @<HAWKEYE-LAN-IP> example.com
dig @<HAWKEYE-LAN-IP> doubleclick.net
```

Only then set Hawkeye as the router's DHCP-provided DNS server. Keep a fallback DNS
path documented during the change.

## Phase 5: Tailnet DNS

After AdGuard Home answers correctly on the LAN, configure Tailscale DNS to use
Hawkeye's Tailscale IP as a nameserver. Prefer split DNS for internal domains;
enable global DNS override only if intended tailnet clients should use AdGuard Home
for general DNS.

From a tailnet client:

```bash
tailscale ping hawkeye
dig @<HAWKEYE-TAILSCALE-IP> example.com
```

## Phase 6: Optional subnet routing

Use this only if tailnet devices must reach LAN devices that do not run Tailscale.
A subnet router is not required for DNS filtering and is not an internet exit node.

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-hawkeye-router.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-hawkeye-router.conf
sudo sysctl --system
sudo tailscale set --advertise-routes=<ACTUAL-LAN-CIDR>
```

Approve the route in the Tailscale admin console and add an explicit access rule.
Do not advertise `0.0.0.0/0` or `::/0`; those are exit-node routes.

## Phase 7: Optional TSDProxy

Install TSDProxy only after the previous phases work. Use the stable TSDProxy v2
image for the first deployment; the v3 documentation is marked preview.

TSDProxy requires access to the local Docker socket. That access is highly
privileged even when the socket is mounted read-only. Do not use `privileged: true`
and do not expose its dashboard unauthenticated on the LAN.

```yaml
services:
  tsdproxy:
    image: almeidapaulopt/tsdproxy:2
    container_name: tsdproxy
    restart: unless-stopped
    ports:
      - "127.0.0.1:8081:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - tsdproxy-data:/data
      - ./config:/config
    extra_hosts:
      - "host.docker.internal:host-gateway"

volumes:
  tsdproxy-data:
```

Use an auth-key file or Docker secret rather than putting a key in tracked YAML.
For a selected local service, use labels such as:

```yaml
labels:
  tsdproxy.enable: "true"
  tsdproxy.name: "example-service"
  tsdproxy.port.1: "443/https:8080/http"
```

Do not expose an unauthenticated `tcp://<LAN-IP>:2375` Docker endpoint. If TSDProxy
later needs to discover containers on Zima, use TSDProxy on Zima, a TLS-authenticated
Docker API, or a tightly restricted socket proxy over Tailscale.

## Verification checklist

- [ ] Hawkeye boots without a graphical desktop.
- [ ] SSH key authentication works in a new session.
- [ ] Docker and Compose work after reboot.
- [ ] AdGuard Home answers DNS on the LAN.
- [ ] The router uses Hawkeye as DNS only after direct tests pass.
- [ ] Local DNS rewrites work.
- [ ] Hawkeye is reachable over Tailscale.
- [ ] Tailnet DNS works through AdGuard Home.
- [ ] No subnet route is advertised unless deliberately enabled.
- [ ] TSDProxy, if enabled, exposes only selected services.
- [ ] No unauthenticated Docker API listens on TCP port 2375.

## Recovery

If DNS fails, restore the router's previous DNS setting, then inspect the stack:

```bash
cd /opt/hawkeye
docker compose ps
docker compose logs --tail=100 adguardhome
sudo ss -lntup | grep -E '(:53|:3000|:8080)' || true
```

Do not delete `/opt/hawkeye/adguard/work` or `/opt/hawkeye/adguard/conf` during
troubleshooting; they contain service state and configuration.

## Upstream references

- [Docker Engine on Debian](https://docs.docker.com/engine/install/debian/)
- [AdGuard Home Docker image](https://hub.docker.com/r/adguard/adguardhome/)
- [Tailscale subnet routers](https://tailscale.com/docs/features/subnet-routers)
- [TSDProxy documentation](https://almeidapaulopt.github.io/tsdproxy/docs/)
- [TSDProxy Docker provider](https://almeidapaulopt.github.io/tsdproxy/docs/v3/providers/docker/)


