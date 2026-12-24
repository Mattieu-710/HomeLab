# 2026-12-20: Homelab monitoring dashboard on the Lenovo Yoga 500

**Date:** 2026-12-20
**Tags:** homelab, proxmox, homepage, uptime-kuma, debian, tailscale, opnsense, truenas

Internal IP addresses are redacted in this public repo.

## Goal

Turn a Lenovo Yoga 500 14ISK laptop (hostname `Athena`) into an always-on wall
dashboard that shows the status of every service in the lab.

## Design

- **The laptop only displays.** It runs Debian 13 with Cinnamon, auto-logs in
  and opens Chromium in kiosk mode.
- **The lab hosts the dashboards.** Homepage and Uptime Kuma run as LXC
  containers on Proxmox, installed with the Proxmox helper scripts.
- **Athena reaches the lab over Tailscale.** It sits on a different subnet from
  the lab, so it uses the subnet route advertised by OPNsense.

```
Athena (Debian 13, Chromium kiosk)
   |  Tailscale subnet route (accept-routes)
   v
Homepage :3000  --widgets-->  Proxmox / TrueNAS / OPNsense / Uptime Kuma
```

## What I did

1. Installed Debian 13 on the laptop (text install, then a desktop).
2. Fixed `sudo` and apt (see problems below), installed Chromium.
3. Auto-login via lightdm, Chromium kiosk in `~/.config/autostart`, screen
   blanking and lid-close actions turned off.
4. Enabled Tailscale route acceptance so Athena can reach the lab subnet.
5. Configured Homepage `services.yaml` with widgets for Uptime Kuma, Proxmox,
   TrueNAS and OPNsense, with secrets kept in `/opt/homepage/.env`.
6. Wrote a Python script that bulk-creates Uptime Kuma monitors and fills a
   `lab` status page (21 monitors at first, then the domain controllers and
   n8n added).

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| `athena is not in the sudoers file` | A root password was set during install, so Debian skipped sudo | `su -`, `apt install sudo`, `usermod -aG sudo athena`, log out and in |
| `Package 'chromium' has no installation candidate` | apt had no online repository | Rewrote `/etc/apt/sources.list` with the Debian mirrors |
| `Missing X server or $DISPLAY` | Ran Chromium from a text-only/SSH session | Run it in the desktop session, or use `DISPLAY=:0` |
| Ping to the lab failed | Athena was on a different subnet from the lab | `tailscale set --accept-routes=true` and approve the route in the admin console |
| Autostart and gsettings had no effect | I had run them as root, so they went to `/root` | Redo as the normal user |
| `/opt/homepage` not found | I was on Athena, not inside the Homepage LXC | Edit config inside the container (`pct enter <CTID>`) |
| Widgets saw old values | `{{HOMEPAGE_VAR_...}}` placeholders were missing from `services.yaml` | Rewrote the file with quoted placeholders, restarted Homepage |
| Proxmox widget 0/0 | Token had no permissions | Give the API token the PVEAuditor role |
| TrueNAS widget 404 | TrueNAS 27 has no REST API (removed in 26) | `version: 2` in the widget and use an `https://` URL |
| TrueNAS key may be revoked | TrueNAS revokes API keys sent over plain HTTP | Always use HTTPS for key auth |
| OPNsense widget 403 | API user lacked privileges | Add Diagnostics: System Activity and Status: Traffic Graph |
| Script reported 21 failures, but monitors existed | Uptime Kuma 2.x returns the ID under a different key | Read both `monitorId` and `monitorID`; re-run skips existing monitors |

## Lessons

- Config files for a service live where the service runs, not where you are
  logged in. Check the prompt hostname before editing.
- Self-signed HTTPS in a homelab: `NODE_TLS_REJECT_UNAUTHORIZED=0` for Homepage.
- Keep API keys in `.env`, not in YAML, and never paste real keys into chats
  or screenshots. I pasted some by accident and rotated them straight away.
- A 403 means the credentials are fine and the permissions are not. A 401
  means the credentials are wrong.
- Re-runnable scripts (skip what exists) make mistakes cheap.

## Current state

- Working: Uptime Kuma, Proxmox (5/5 VMs, 8/8 LXCs) and TrueNAS widgets.
- Uptime Kuma: 24 up, 2 down. The 2 are both for one Proxmox node that does not
  answer on the network (not in the firewall ARP table either).
- OPNsense widget: was returning 403, waiting on the privilege change.

## Still to do

- [x] Bring the offline Proxmox node back online, or pause its monitors (done 2026-12-22, node is back online)
- [x] Confirm the OPNsense widget works after the privilege change
- [ ] Add AdGuard Home and Nginx Proxy Manager widgets
- [ ] Identify unknown devices in the firewall ARP table and monitor them
- [ ] Clear the sample bookmarks from Homepage
- [ ] Consider giving Athena a wired connection to the lab LAN

## Update 2026-12-22

- The Proxmox node that was offline is back online, so the two failing Uptime
  Kuma monitors for it should recover.
- OPNsense widget works after the privilege change

## Update 2026-12-24

- The Proxmox node that was down is back up, on IP 192.168.0.140.
