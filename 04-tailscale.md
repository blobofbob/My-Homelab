# 04 — Tailscale
 
Tailscale is an encrypted mesh VPN built on WireGuard. Every device you add to your tailnet gets Tailscale IP and a MagicDNS hostname, and they can all reach each other directly regardless of what network they are on.
 
For this homelab, Tailscale does three things: provides secure SSH access to the Pi from anywhere, acts as the transport layer for all private services (Pi-hole admin, OpenClaw, n8n, Vaultwarden), and optionally lets other devices route their internet traffic through the Pi as an exit node.
 
**Prerequisites:** [01 — Initial Setup](01-initial-setup.md) complete.
 
---
 
## Installation
 
The official one-line installer handles the apt repository and package install: [6]
 
```bash
curl -fsSL https://tailscale.com/install.sh | sh
```
 
Bring Tailscale up and authenticate:
 
```bash
sudo tailscale up
```
 
This prints a URL — open it in a browser, log in to your Tailscale account, and the Pi will appear in your tailnet. Once authenticated, confirm it is connected:
 
```bash
tailscale status
```
 
Note down the Tailscale IP and MagicDNS hostname, which can be found in the admin panel at `https://login.tailscale.com/admin/machines` — you will use them throughout the remaining guides:
 
```bash
# Tailscale IP
tailscale ip -4
```
 
---
 
## SSH over Tailscale
 
Tailscale SSH lets you connect to the Pi with a simple browser based authentication (logging into your account). Enable it: [7]
 
```bash
sudo tailscale up --ssh
```
 
From another device on the tailnet:
 
```bash
ssh your-username@your-pi's-tailscale-ipv4
```
 
> **Why this is better than "normal" SSH:** SSH exposes port 22 to the internet, however Tailscale's SSH only accepts connections from devices authenticated on your tailnet, so with the docker rules that will be configured later, it removes the need for a password when logging in.

> **What Tailscale SSH replaces:** with `--ssh` on, `tailscaled` answers port 22 itself for connections that arrive over the tailnet, and Tailscale's access control policy decides who may connect [51]. The Pi's own `sshd` is not involved, so those logins never ask for a password and need no `authorized_keys` file. `sshd` and its configuration are left unmodified, and it keeps serving connections that do not come through Tailscale [51]. It follows that `sshd` settings, such as the SSH hardening in [12 — Lynis](12-lynis.md), do not govern Tailscale SSH sessions. That conclusion comes from the documentation and was not tested separately. Who may connect over Tailscale SSH is decided by the [access control policy](#access-control-policy).

> **On this Pi:** `sudo tailscale debug prefs | jq .RunSSH` prints `true`, logins from the tailnet never ask for a password, and there is no `authorized_keys` file.
 
After confirming SSH over Tailscale works, it is safe to restrict port 22 in UFW to tailnet-only access. This is handled in [11 — UFW](11-ufw.md) with a single `ufw allow in on tailscale0` rule that covers SSH alongside every other tailnet services.
 
---
 
## Exit node (optional)
 
An exit node lets other devices on your tailnet route all their internet traffic through the Pi. This means your phone or laptop can use your home internet connection while away — useful for accessing local-network resources or for privacy on untrusted networks.
 
Enable the Pi as an exit node: [8]
 
```bash
sudo tailscale up --ssh --advertise-exit-node
```
 
Then in the Tailscale admin panel at `https://login.tailscale.com/admin/machines`, find the Pi and approve it as an exit node. On each device that should use it, select the Pi as the exit node in the Tailscale app.

If you restrict the [access control policy](#access-control-policy), every device that uses the Pi as its exit node also needs a rule that allows `autogroup:internet`. The default allow-all policy covers this without a separate rule.
 
You also need to enable IP forwarding on the Pi for exit node traffic to route correctly:
 
```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```
 
---
 
## MagicDNS and HTTPS certificates
 
MagicDNS gives every device on the tailnet a stable hostname (e.g. `raspberrypi.tail7aae4f.ts.net`) that resolves to its Tailscale IP. Tailscale can also issue valid TLS certificates for these hostnames — this is what allows the private services (Pi-hole, OpenClaw, n8n, Vaultwarden) to be served over HTTPS without Certbot or a public domain.
 
In the Tailscale admin panel at `https://login.tailscale.com/admin/dns`, confirm both **MagicDNS** and **HTTPS Certificates** are enabled.
 
---
 
## Tailscale Serve
 
Tailscale Serve is a built-in reverse proxy that forwards HTTPS requests on the tailnet to a local port on the Pi. It is how every private service in this homelab gets its tailnet URL. [10]
 
The general form of the command:
 
```bash
tailscale serve --bg --https=PORT http://YOUR_PI'S_MDNS_IP:PORT
```
 
- `--bg` runs the rule in the background and persists it across reboots.
- `--https=PORT` is the port Tailscale uses to forward your service on the tailnet.
**Example — Pi-hole web admin:**
 
```bash
tailscale serve --bg --https=8446 http://100.101.7.56:8080
```
 
Pi-hole's web admin is then reachable at `https://raspberrypi.tail7aae4f.ts.net:8446/admin` from any device on your tailnet.
 
Verify any Serve rule with:
 
```bash
tailscale serve status
```
 
Serve rules persist across reboots.
 
---
 
## Access control policy

A new tailnet starts with a policy that lets every device reach every port on every other device. That is convenient, but one compromised device could then reach every service on the Pi. This section replaces it with rules that name which device may reach which port. Tailscale denies whatever no rule allows [52].

The policy is a single file, edited under **Access controls** in the admin console [53]. It is written in HuJSON, which is JSON that also allows comments and trailing commas. These are the parts used here:

| Part | What it does |
|---|---|
| `hosts` | Gives a name to an IP address, so the rules read clearly |
| `grants` | Each rule lets a source reach a destination on the listed ports (`"ip": ["*"]` means every port) [52] |
| `ssh` | Says who may use Tailscale SSH, as which Linux user, and whether the browser sign-in is repeated (`check` mode) [51] |
| `tests` | Statements that must stay true. The editor refuses to save the file if one fails [52] [53] |

Tailscale SSH needs both a `grants` rule that reaches port 22 and an `ssh` rule [51].

### Before you edit

Copy the whole current policy into a text file and keep it. That is your way back.

### The policy used here

`KALI_IP`, `WINDOWS_IP` and `PHONE_IP` are placeholders for the Tailscale IPs of an example of a set of laptops and a phone, and `100.101.7.56` is the Pi. Find yours with `tailscale status`, and replace them in both `hosts` and `tests` before you save. The ports 8443 to 8446 are the Tailscale Serve ports listed in the [Reference](reference.md#port-map).

```jsonc
{
	"hosts": {
		"pi":     "100.101.7.56",
		"kali":   "KALI_IP",
		"winlap": "WINDOWS_IP",
		"iphone": "PHONE_IP",
	},

	"grants": [
		// Laptops: every port on the Pi (SSH, services, DNS)
		{"src": ["kali", "winlap"], "dst": ["pi"], "ip": ["*"]},

		// Phone: the four Serve ports (OpenClaw, n8n, Vaultwarden, Pi-hole admin) and DNS
		{"src": ["iphone"], "dst": ["pi"], "ip": ["tcp:8443", "tcp:8444", "tcp:8445", "tcp:8446", "tcp:53", "udp:53"]},

		// All three may use the Pi as an exit node
		{"src": ["kali", "winlap", "iphone"], "dst": ["autogroup:internet"], "ip": ["*"]},
	],

	"ssh": [
		// SSH into your own devices, as a normal user only, with a repeated sign-in (check mode)
		{
			"action": "check",
			"src":    ["autogroup:member"],
			"dst":    ["autogroup:self"],
			"users":  ["autogroup:nonroot"],
		},
	],

	"tests": [
		{
			"src":    "PHONE_IP",
			"accept": ["100.101.7.56:8443", "100.101.7.56:8444", "100.101.7.56:8445", "100.101.7.56:8446", "100.101.7.56:53"],
			"deny":   ["100.101.7.56:22", "100.101.7.56:8080", "100.101.7.56:18789", "100.101.7.56:5678", "100.101.7.56:8096"],
		},
		{
			"src":    "WINDOWS_IP",
			"accept": ["100.101.7.56:22", "100.101.7.56:8444", "100.101.7.56:8080"],
		},
		{
			"src":    "KALI_IP",
			"accept": ["100.101.7.56:22", "100.101.7.56:8443"],
		},
	],
}
```

What the rules mean:

- **Laptops** reach everything on the Pi, including SSH and DNS.
- **The phone** gets only the four Serve ports and DNS. Serve runs on the Pi and connects to each service from there, so the phone does not need the Docker ports (18789, 5678, 8096) or Pi-hole's own port 8080. The `deny` line checks exactly that.
- **DNS needs its own rule.** [02 — Pi-hole](02-pi-hole.md) makes the Pi the DNS server for the whole tailnet, so every device needs port 53 (TCP and UDP) on the Pi. A device without it cannot look up names.
- **The exit node needs a rule too.** A device that uses the Pi as its exit node needs a grant to `autogroup:internet`.
- **No rule connects the three client devices to each other**, so laptop-to-laptop and laptop-to-phone traffic is blocked. Add a grant if you need it. The Pi can still answer devices, but it can no longer start connections to them.
- **The `ssh` rule** is the default one with `root` removed from `users`, so only normal Linux users can log in. Check mode asks for a fresh browser sign-in once the check period (12 hours by default) has passed [51].

### Testing and rolling back

- **Before saving:** the editor runs the `tests` and refuses to save if one fails. **Preview rules** shows what a user's devices can reach [53].
- **After saving** (rules take effect within seconds, and a policy change ends open SSH sessions [51]), check from your devices:
  - `tailscale ping --tsmp 100.101.7.56` and `tailscale ping --icmp 100.101.7.56`. The first only tests that the devices can talk. The second also goes through the policy. If the first works and the second fails, a rule is blocking [53].
  - `ssh YOUR_USER@100.101.7.56` works from a laptop and is refused from the phone.
  - `dig @100.101.7.56 example.com +short` returns an address.
  - With the Pi selected as exit node, `curl -s https://ifconfig.me` prints your home's public IP.
  - Each service opens on its Serve port.
- **To undo:** paste your saved copy back and save, or open **Configuration logs** in the admin console and revert to an earlier policy [53]. Reverting from the logs is not possible if you manage the policy with GitOps [53]. The admin console is an ordinary website, not reached through the tailnet, so a bad rule does not lock you out of it.

> **On this Pi:** The policy saved on the first try. SSH works from a laptop and is refused from the phone. On the phone, Pi-hole, Vaultwarden, OpenClaw, n8n and the exit node work.

### Account and device settings

Check these in the admin console:

- **Two-factor sign-in.** You sign in to Tailscale through an identity provider (Google, Github, etc...), so two-step verification is set on that account. That account can edit this policy and approve SSH check-mode sign-ins, so protect it first.
- **Key expiry.** Device keys expire after 180 days by default [54]. When the Pi's key expires, the Pi leaves the tailnet, and with UFW ([11](11-ufw.md)) allowing SSH only over `tailscale0`, you would need the physical console. To disable expiry for the Pi, open **Machines**, then the device's menu, then **Disable key expiry** [54]. The cost is a key that does not expire, so keep device approval on. An expired key is renewed with `sudo tailscale up --force-reauth` on the Pi [54].
- **Device approval.** Under **Settings → Device management**, new devices can be made to wait for an admin's approval before they join.

---

## Useful commands
 
```bash
# Check connection status
tailscale status
 
# Show Tailscale IP
tailscale ip -4
 
# Show all active Serve rules
tailscale serve status
 
# Ping another tailnet device by MagicDNS hostname
tailscale ping raspberrypi.tail7aae4f.ts.net
 
# Check Tailscale daemon logs
sudo journalctl -u tailscaled -f
 
# Re-authenticate (if the node expires)
sudo tailscale up
```
 
---
 
## Troubleshooting
 
**`tailscale status` shows the node as offline**
 
The Tailscale daemon may have stopped. Restart it:
 
```bash
sudo systemctl restart tailscaled
sudo tailscale up
```
 
---
 
**Serve rule not working after adding it**
 
Check the rule is listed:
 
```bash
tailscale serve status
```
 
If it is listed but the URL is not reachable, verify the destination port is actually listening:
 
```bash
sudo ss -tlnp | grep DESTINATION_PORT
```
 
If nothing is listening on that port, the upstream service is not running.
 
---
 
**A device cannot reach a service after a policy change**

Find out whether the policy is the cause. `tailscale ping --tsmp 100.101.7.56` only tests that the devices can talk, and `tailscale ping --icmp 100.101.7.56` also goes through the policy. If the first works and the second fails, a rule is blocking the connection [53]. If both work, check that the port you need is listed in a `grants` rule. If you cannot find the cause quickly, restore your saved copy of the previous policy. If a device can no longer look up names, check that it has the grant for port 53 (TCP and UDP) on the Pi.

---

**Next:** [05 — Tor](05-tor.md)
 
**Sources:** [6] [7] [8] [9] [10] [51] [52] [53] [54]