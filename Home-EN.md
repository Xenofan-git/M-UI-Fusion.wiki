# M-UI Fusion — official documentation

[Русская документация](Home) · **English**

M-UI Fusion is an open-source Mihomo management panel based on m-ui v0.3.3, with its own subscription, balancer, routing, monitoring and recovery features. This guide documents **Xenofan-git/M-UI-Fusion**, stable v1.0.3, not upstream m-ui or HydraRoute Core.

[Repository](https://github.com/Xenofan-git/M-UI-Fusion) · [Download v1.0.3](https://github.com/Xenofan-git/M-UI-Fusion/releases/tag/v1.0.3) · [Quick installation](Installation-EN) · [Backup and updates](Backup-Update-EN)

## User guide

- [First setup from scratch](Quick-Start-EN)
- [Overview and architecture](Overview-EN)
- [Installation and removal](Installation-EN)
- [Docker: installation and maintenance](Docker-EN)
- [LXC and Proxmox](LXC-EN)
- [Panel settings and security](Panel-Settings-EN)
- [Inbounds and outbounds](Connections-EN)
- [Outbound subscriptions](Subscriptions-EN)
- [Balancers and filters](Balancers-EN)
- [Routing and Geo](Routing-EN)
- [DNS and Sniffer](DNS-Sniffer-EN)
- [TProxy settings](TProxy-EN)
- [Smart Health Monitor](Smart-Health-EN)
- [Mihomo Watchdog](Watchdog-EN)
- [Diagnostics and logs](Diagnostics-EN)
- [TLS and remote access](Remote-Access-EN)
- [Backup and updates](Backup-Update-EN)
- [SSH management](SSH-Management-EN)
- [Client subscriptions and Multi-control](Client-Subscriptions-EN)
- [Troubleshooting](Troubleshooting-EN)

## Important notes

- The panel manages its own Mihomo process and leaves OS routes, LTE and Tailscale unchanged by default. Explicitly enabling TProxy creates only its scoped ingress LAN rules.
- Smart Health Monitor and Watchdog are separate opt-in mechanisms. External availability tests do not establish that every client connection works.
- Download the installer from Releases; the web updater compares build checksums. [v1.0.3 changes](https://github.com/Xenofan-git/M-UI-Fusion/releases/tag/v1.0.3).

This guide is based on the fork's code and acceptance tests. Upstream: [RomanovCaesar/m-ui](https://github.com/RomanovCaesar/m-ui); core: [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo). GPL-3.0. Use only in authorized networks.
