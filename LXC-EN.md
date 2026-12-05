[Home](Home-EN) · [Русский](LXC-RU)

# LXC and Proxmox

Use an unprivileged Debian 13 or Ubuntu 24.04 container with systemd as PID 1, a veth/bridge interface, assigned IP, package and GitHub access. Ordinary HTTP/SOCKS5/Mixed proxy listeners do not require a privileged container, TUN or mandatory nesting. Size memory for the number of nodes and concurrent probes, and disk for binaries, downloads, snapshots and logs. Grant extra permissions only as needed.

## Setup

1. Create a container using normal Proxmox tools.
2. Start it, open its console and check systemd-detect-virt, uname -m, ip -4 addr, ip route and df -h.
3. Run the [installer](Installation-EN); omit sudo as root.
4. For LAN use 0.0.0.0 and open the reported URL from the host or an authorized network device.
5. For VPN access configure a route to the container; public HTTPS requires TLS and appropriate firewall rules.
6. Verify login, Mihomo, configured listeners and autostart after a planned container restart.

## Validation

Debian and Ubuntu ARM64 unprivileged LXC on Proxmox VE 9.3.1 passed installation, missing dependencies, update preservation, rollback, removal retaining data, restoration, clean reinstall, restart and network access. Debian AMD64 passed 15/15 checks including low disk and interrupted install. Ubuntu AMD64 passed real install/update/remove CI. Same-version browser replacement was tested in isolated LXC with Chromium.

## Troubleshooting

Check the client's route, container IP, actual port and full path, service status and journal. Host, Proxmox and guest firewalls are independent. Do not disable them or make a container privileged simply to expose the web UI. TUN and transparent routing require separate configuration and are not covered by ordinary LXC acceptance.
