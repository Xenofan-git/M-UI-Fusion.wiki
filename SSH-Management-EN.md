[Home](Home-EN) · [Русский](SSH-Management-RU)

# SSH management

Run `sudo m-ui` (m-ui as root). This is the installed manager, not the installer's four-action menu.

| Option | Action |
|---|---|
| 1–5 | Start, stop, restart, status, logs |
| 6–9 | Settings, configure, reset credentials, reset path |
| 10–11 | Enable/disable autostart |
| 12 | Update |
| 13 | Uninstall |
| 14 | TLS |
| 15 | Clear logs |
| 0 | Exit |

```bash
sudo m-ui status
sudo m-ui logs
sudo m-ui restart
sudo m-ui settings
sudo m-ui --lang en
sudo m-ui ssl
```

Restart only when needed: traffic may be interrupted. Settings output may contain private information. Use reset-credentials or reset-path only for intended recovery and record new values. Prefer official installer --remove for data-retaining removal. [Installation](Installation-EN) · [Updates](Backup-Update-EN).
