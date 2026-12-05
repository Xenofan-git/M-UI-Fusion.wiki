[Home](Home-EN) · [Русский](Troubleshooting-RU)

# Troubleshooting

| Symptom | Check |
|---|---|
| Panel unavailable | Service, IP, port, complete path, bind, firewall, TLS |
| Login fails | Correct panel/username; reset-credentials if necessary |
| Path changed, 404 | New URL; reset-path if necessary |
| Core fails to start | Logs, YAML, core version, occupied ports, disk |
| Panel works, proxy fails | Core, listener, auth, client route |
| Direct works, proxy fails | Node/group, subscription, rule and DNS |
| Empty group | Filters, selected members, source format |
| All nodes offline | Controls, host network, WAN and DNS |
| Watchdog healthy, clients offline | API responds; separately test client traffic |
| No update offered | Compare actual SHA-256; old builds may need SSH update |
| Low disk | df -h, logs/backups; preserve working data |
| Certificate error | Expiry, name/IP, chain, clock |
| LXC unreachable | IP/bridge, systemd, host/guest firewall, panel path |

Diagnose before reinstalling. Start with sudo m-ui status, service logs and actual address. Back up, change one setting at a time, compare direct versus real proxy requests. Verify binary digest on upgrades.

Report OS/architecture, LXC/VM/native environment, panel version/digest, Mihomo version, reproduction steps and redacted logs. Never attach raw state.json, keys, passwords, subscription URLs or private addresses. [Issues](https://github.com/Xenofan-git/M-UI-Fusion/issues) · [Diagnostics](Diagnostics-EN).
