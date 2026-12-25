[Home](Home-EN) · [Русский](Backup-Update-RU)

# Backup and updates

Export a panel backup and keep it outside the installation directory with private permissions. For full recovery retain both binaries, state.json, config.yaml, service definition and external TLS keys. Stop the service for a planned consistent full archive; verify extraction. state.json.bak is a fallback, not an independent full backup. Installer creates verified configuration snapshots under data/backups/ (three retained by default).

## Web update

Update panel checks the official stable release and BINARY-SHA256SUMS for same-version replacements. An identical build needs no replacement. Confirm only after backup. Standard native systemd Linux supports automatic updates; other deployments may open the release page. Temporary disconnection is possible during replacement. Check final result, login and traffic; do not run concurrent updates.

## SSH update

Older builds need the official installer from [release assets](https://github.com/Xenofan-git/M-UI-Fusion/releases/tag/v1.0.3), not old tag source. Use --update as described in [Installation](Installation-EN). Existing Mihomo is retained unless --update-mihomo is requested.

```bash
sudo sha256sum /usr/local/m-ui/m-ui
sudo /usr/local/m-ui/m-ui version
sudo m-ui status
```

Compare actual digest to BINARY-SHA256SUMS for the architecture. On detected errors the installer attempts rollback; if incomplete, use retained recovery files and independent backup, not clean reinstall over working data.

Verify login, URL, subscriptions, groups, rules, inbounds, core, TLS, monitoring, autostart, real traffic and logs. Verify the actual binary SHA-256, not just its version.

Disable TProxy before downgrading to a binary without TProxy support; see [guide](TProxy-EN).
