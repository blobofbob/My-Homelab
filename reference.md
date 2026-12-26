# Reference — Raspberry Pi Homelab
 
Quick-access tables for every guide. All port numbers, file paths, and sources live here so each guide can cross-reference this page rather than define them independently.
 
---
 
## Hardware
 
| Component | Specification |
|---|---|
| Board | Raspberry Pi 4 Model B |
| RAM | 8 GB |
| Storage | ~29 GB SD card (that comes with the starter kit) |
| OS | Debian 13 Trixie (64-bit) |
| Network | Ethernet only — Wi-Fi disabled via rfkill |
| Tailscale IP | `100.101.7.56` |
| MagicDNS hostname | `raspberrypi.tail7aae4f.ts.net` |
| .onion address | `male3e4xwgo4swc7awciiw2vrqsok26uz3ywucte5kcvrcxsluob7kyd.onion` |
 
> The Tailscale IP and MagicDNS hostname are assigned by Tailscale and specific to this machine. If you are following these guides on your own Pi, substitute your own values wherever `100.101.7.56` and `raspberrypi.tail7aae4f.ts.net` appear.
 
---
 
## Active services
 
| Service | What it does |
|---|---|
| Pi-hole | Network-wide ad blocker and DNS server — covers both the local network and the tailnet |
| Apache | Public web server, serves these guides at gabriel.fortin-cara.org |
| Tailscale | Encrypted mesh VPN; provides SSH into my Pi, Tailscale Serve (reverse proxy), and MagicDNS |
| Tor relay | Contributes bandwidth to the Tor anonymity network |
| Tor hidden service | .onion mirror of these guides, served by Apache via torrc |
| Docker | Container for OpenClaw, n8n, and Vaultwarden |
| UFW | Deny-by-default firewall; works alongside Docker's own forwarding chains |
| OpenClaw | AI agent framework (Google Gemma 4 31B primary, Groq backup) |
| n8n | Workflow automation engine, integrated with OpenClaw |
| Vaultwarden | Self-hosted password manager |
| msmtp | Outbound-only mail relay (Gmail app password) — shared notification layer for Lynis, AIDE, unattended-upgrades, CrowdSec, and Trivy |
| Lynis | Weekly CIS-style security audit (CISOfy repo) |
| AIDE | Nightly file integrity monitoring |
| unattended-upgrades | Automatic patching across Debian's own repos and every third-party repo added by these guides |
| CrowdSec | Log-based intrusion detection, engine + iptables firewall bouncer |
| Trivy | Weekly vulnerability, image-configuration and secret scan of the three container images, run as a digest-pinned container with no network access during scans; emails only new fixable findings |
 
---
 
## Port map
 
### Public — reachable from the internet
 
| Port | Protocol | Service |
|---|---|---|
| 80 | TCP | Apache HTTP |
| 443 | TCP | Apache HTTPS |
| 9001 | TCP | Tor relay (ORPort) |
| 25565 | TCP | Minecraft Java *(optional — only when server is running ,also reachable on the local network)* |
| 19132 | UDP | Minecraft Bedrock *(optional)* |
| 19133 | UDP | Minecraft Bedrock *(optional)* |
 
### Local network only
 
| Port | Protocol | Service | Restriction |
|---|---|---|---|
| 53 | TCP/UDP | Pi-hole DNS | `192.168.1.0/24` only |
 
### Tailscale only — HTTPS via Tailscale Serve
 
| Tailscale Serve port | Forwards from | Service |
|---|---|---|
| 8443 | `100.101.7.56:18789` | OpenClaw web interface |
| 8444 | `100.101.7.56:5678` | n8n editor |
| 8445 | `100.101.7.56:8096` | Vaultwarden |
| 8446 | `100.101.7.56:8080` | Pi-hole web admin |
 
> Pi-hole's web admin listens on port 8080, and Tailscale Serve forwards HTTPS requests on port 8446 to it. Once UFW ([11 — UFW](11-ufw.md)) is configured, port 8080 is not reachable from the local network — only the `tailscale0` interface is allowed in, so port 8446 is the only way to reach the Pi-hole admin panel. Port 22 (SSH) is tailnet-only for the same reason.
 
### Internal Docker ports
 
| Port | Service | Bound to |
|---|---|---|
| 18789 | OpenClaw | `100.101.7.56` + `127.0.0.1` |
| 5678 | n8n | `100.101.7.56` + `127.0.0.1` |
| 8096 | Vaultwarden | `100.101.7.56` + `127.0.0.1` |
 
> Each Docker service is bound to both the Tailscale IP (so Tailscale Serve can proxy to it) and `127.0.0.1` (so health checks and CLI commands can reach it from the Pi host without going through Tailscale).

### Loopback only — not exposed anywhere, no UFW rule needed

| Port | Service | Notes |
|---|---|---|
| 8090 | CrowdSec Local API (LAPI) | Moved from the default 8080 — conflicted with Pi-hole's web admin. Only the local firewall bouncer talks to it. |
 
---
 
## Key file paths
 
| Path | What |
|---|---|
| `/etc/tor/torrc` | Tor configuration — relay and hidden service settings |
| `/var/lib/tor/hidden_service/` | Tor hidden service directory (root-protected — requires `sudo` at time of writing) |
| `/var/lib/tor/other_hidden_service/` | The same hidden service directory under the name it has on the author's Pi (see [05 — Tor](05-tor.md)) |
| `/etc/apache2/sites-available/` | Apache virtual host config files |
| `/var/www/html/` | Apache document root |
| `/etc/letsencrypt/` | Certbot certificates and renewal config |
| `/etc/ufw/before.rules` | UFW low-level iptables rules (`*filter` block) |
| `~/ai-stack/` | OpenClaw + n8n Docker Compose project |
| `~/ai-stack/.env` | AI stack environment variables |
| `~/ai-stack/openclaw-data/` | OpenClaw persistent data |
| `~/vaultwarden/` | Vaultwarden Docker Compose project |
| `~/vaultwarden/.env` | Vaultwarden environment variables |
| `~/vaultwarden/vaultwarden-data/` | Vaultwarden database, attachments, and encryption keys — **back this up** |
| `/etc/msmtprc` | System-wide mail relay config (Gmail app password) — root-only readable, root's crontab `MAILTO` routes through it |
| `/etc/logrotate.d/msmtp` | Rotates `/var/log/msmtp.log` weekly and keeps six compressed copies ([12 — Lynis](12-lynis.md)) |
| `/etc/apt/sources.list.d/cisofy-lynis.list` | Lynis apt repo (CISOfy) |
| `/var/log/lynis-report.dat` | Lynis machine-readable report — grep for `^warning\|^suggestion` |
| `/etc/aide/aide.conf` | AIDE main config |
| `/etc/aide/aide.conf.d/` | AIDE rule fragments — Debian's own package ships a watch-everything-by-default ruleset here, ours adds exclusions on top |
| `/var/lib/aide/aide.db` | AIDE's live integrity database |
| `/var/log/aide/aide.log` | AIDE check reports (rotated weekly, 6 generations) |
| `/etc/apt/apt.conf.d/52unattended-upgrades-local` | Our unattended-upgrades scope/reboot config (local override, package's own `50unattended-upgrades` untouched) |
| `/etc/apt/apt.conf.d/20auto-upgrades` | Enables the periodic apt timer that runs unattended-upgrades |
| `/etc/systemd/system/apt-daily.timer.d/override.conf` | Retimes the update-check timer to 01:00 |
| `/etc/systemd/system/apt-daily-upgrade.timer.d/override.conf` | Retimes the install timer to 01:30 |
| `/etc/crowdsec/config.yaml` | CrowdSec engine config, incl. LAPI `listen_uri` |
| `/etc/crowdsec/bouncers/crowdsec-firewall-bouncer.yaml` | Firewall bouncer config, incl. `iptables_chains` |
| `/etc/crowdsec/notifications/email.yaml` | CrowdSec email notification plugin |
| `/etc/crowdsec/profiles.yaml` | Wires notification plugins to remediation decisions |
| `/etc/systemd/system/crowdsec-hubupdate.service.d/override.conf` | Fixes the Hub update timer's boot-race with network readiness |
| `~/trivy/` | Trivy project folder: scripts, pinned image digests, ignore file, database cache, saved results |
| `~/trivy/pinned.env` | Pinned Trivy and cosign image digests |
| `~/trivy/.trivyignore.yaml` | Accepted risks, each with a reason and a review date |
| `~/trivy/trivy-weekly.sh` | Weekly scan job (root crontab, Sunday 05:00) |
| `~/trivy/trivy-heartbeat.sh` | Monthly "still running" email (root crontab, 1st of the month, 06:00) |
| `~/trivy/cache/` | Trivy vulnerability database (about 1.7 GB) |
| `~/trivy/state/` | Previous scan results, run log, and `last-success` timestamp |
| `~/backups/pre-update-<date>/` | Data backups and image IDs made before an image update ([16](16-trivy.md#updating-the-images)) |
 
---
 
## Sources
 
| # | URL |
|---|-----|
| [1] | https://discourse.pi-hole.net/t/how-do-i-configure-my-devices-to-use-pi-hole-as-their-dns-server/245 |
| [2] | https://burstbytes.com.au/best-2026-pi-hole-blocklists-and-how-to-install-them/ |
| [3] | https://www.tomshardware.com/news/raspberry-pi-web-server,40174.html |
| [4] | https://www.sunfounder.com/blogs/news/raspberry-pi-apache-server-setup-step-by-step-installation-and-configuration |
| [5] | https://pimylifeup.com/raspberry-pi-ssl-lets-encrypt/ |
| [6] | https://tailscale.com/install |
| [7] | https://tailscale.com/learn/how-to-ssh-into-a-raspberry-pi#enabling-tailscale-ssh-access |
| [8] | https://tailscale.com/kb/1103/exit-nodes?tab=linux |
| [9] | https://tailscale.com/kb/1114/pi-hole |
| [10] | https://tailscale.com/kb/1242/tailscale-serve |
| [11] | https://community.torproject.org/relay/setup/guard/debian-ubuntu/ |
| [12] | https://community.torproject.org/relay/setup/post-install/ |
| [13] | https://www.minecraft.net/en-us/download/server |
| [14] | https://forums.raspberrypi.com/viewtopic.php?t=342095 |
| [15] | https://raspberrytips.com/minecraft-server-raspberry-pi/ |
| [16] | https://docs.papermc.io/paper/updating/ |
| [17] | https://docs.papermc.io/paper/next-steps/ |
| [18] | https://papermc.io/downloads/ |
| [19] | https://geysermc.org/download?project=geyser |
| [20] | https://geysermc.org/download/?project=floodgate |
| [21] | https://raspberrypi-guide.github.io/other/Improve-raspberry-pi-security |
| [22] | https://www.youtube.com/watch?v=aFXV-lt-CL4 |
| [23] | https://momentum-fw.dev/update?version=42630e91 |
| [24] | https://www.digitalocean.com/community/tutorials/apache-configuration-error-ah00558-could-not-reliably-determine-the-server-s-fully-qualified-domain-name |
| [25] | https://docs.docker.com/engine/install/debian/ |
| [26] | https://docs.openclaw.ai/install/docker |
| [27] | https://docs.openclaw.ai/install/raspberry-pi |
| [28] | https://docs.n8n.io/ |
| [29] | https://docs.openclaw.ai/providers/groq |
| [30] | https://docs.openclaw.ai/providers/google |
| [31] | https://github.com/dani-garcia/vaultwarden/wiki |
| [32] | https://wiki.debian.org/msmtp |
| [33] | https://www.marlam.de/msmtp/ |
| [34] | https://cisofy.com/documentation/lynis/ |
| [35] | https://packages.cisofy.com/community/lynis/deb/ |
| [36] | https://manpages.debian.org/testing/aide/aide.conf.5.en.html |
| [37] | https://wiki.debian.org/UnattendedUpgrades |
| [38] | https://wiki.debian.org/AptCronJob |
| [39] | https://manpages.debian.org/testing/unattended-upgrades/unattended-upgrades.8.en.html |
| [40] | https://docs.crowdsec.net/u/getting_started/installation/linux/ |
| [41] | https://docs.crowdsec.net/u/bouncers/firewall/ |
| [42] | https://docs.crowdsec.net/u/observability/notification-plugins/ |
| [43] | https://hub.crowdsec.net/ |
| [44] | https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23 |
| [45] | https://trivy.dev/docs/v0.76/guide/scanner/vulnerability |
| [46] | https://www.first.org/epss/model |
| [47] | https://www.first.org/epss/api |
| [48] | https://api.first.org/epss |
| [49] | https://cisa.gov/known-exploited-vulnerabilities |
| [50] | https://github.com/cisagov/kev-data |
| [51] | https://tailscale.com/docs/features/tailscale-ssh |
| [52] | https://tailscale.com/docs/reference/syntax/policy-file |
| [53] | https://tailscale.com/docs/features/tailnet-policy-file/manage-tailnet-policies |
| [54] | https://tailscale.com/docs/features/access-control/key-expiry |
