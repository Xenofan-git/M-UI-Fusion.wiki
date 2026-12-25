[Home](Home-EN) · [Русский](Installation-RU)

# Installation, update and removal

## Requirements

Linux with running systemd or OpenRC, package repositories and GitHub access, free disk space and root or authorized sudo. Tested Debian and Ubuntu AMD64/ARM64, including unprivileged Proxmox VE 9.3.1 ARM64 LXC. Linux archives: amd64, arm64, 386, armv5, armv6, armv7, s390x. Windows AMD64 has a separate ZIP; Docker is documented separately in the README. An archive does not imply full runtime acceptance on every architecture.

## Quick installation

Run on the target server over SSH or in the container console:

```bash
bash -c 'set -eu; export PATH="$PATH:/usr/sbin:/sbin"; admin=(); if ((EUID != 0)); then command -v sudo >/dev/null || { echo "Run as root or use an authorized sudo account" >&2; exit 1; }; admin=(sudo); fi; if ! command -v curl >/dev/null || { [ ! -s /etc/ssl/certs/ca-certificates.crt ] && [ ! -s /etc/pki/tls/certs/ca-bundle.crt ] && [ ! -s /etc/ssl/cert.pem ]; }; then command -v apt-get >/dev/null || { echo "Install curl and CA certificates with your package manager" >&2; exit 1; }; "${admin[@]}" apt-get update; "${admin[@]}" apt-get install -y --no-install-recommends curl ca-certificates; fi; f=$(mktemp); trap "rm -f -- $(printf %q "$f")" EXIT; curl -fsSL --proto "=https" --proto-redir "=https" --retry 3 https://github.com/Xenofan-git/M-UI-Fusion/releases/download/v1.0.3/install.sh -o "$f"; bash -n "$f"; "${admin[@]}" bash "$f" --version v1.0.3'
```

On minimal Debian/Ubuntu the bootstrap installs missing curl and CA certificates. The installer checks architecture, dependencies, init and disk space, downloads and verifies SHA256SUMS, and validates runnable binaries. Mihomo is installed if needed.

A new installation generates an unused five-digit port, a 16-character path, 14-character username and 16-character password. The TLS menu offers 1 — Let's Encrypt domain, 2 — short-lived IP certificate, 3 — existing certificate/key, 4 — skip (default). Public access requires HTTPS and appropriate network setup.

After enabling and starting the service, readiness checks the login page and eligible assigned IPv4 in LAN mode. Save the final summary (panel/core version, OS, architecture, virtualization, IP, port, path, full URL, username, new password, TLS, service state, backup and management command). Keep credentials private.

## Custom options

With curl installed, download the official release script:

```bash
workdir=$(mktemp -d)
curl -fsSL --proto '=https' --proto-redir '=https' --retry 3 \
  https://github.com/Xenofan-git/M-UI-Fusion/releases/download/v1.0.3/install.sh -o "$workdir/install.sh" &&
bash -n "$workdir/install.sh" &&
sudo bash "$workdir/install.sh" --version v1.0.3 --port 34567 --access lan --no-ssl
```

Omit sudo as root. Port 34567 is an example. --access lan binds 0.0.0.0, --access local binds 127.0.0.1, --listen-ip selects an assigned address, --no-ssl skips TLS. Run `bash "$workdir/install.sh" --help` for options. Do not expose HTTP publicly.

## Existing-installation menu

| Option | Result |
|---|---|
| 1 — Update | Retain configuration, credentials, address and existing Mihomo by default |
| 2 — Reinstall | Create new configuration, retain previous data directory separately |
| 3 — Remove | Stop/disable service; remove unit, bundled binaries and manager; retain data |
| 0 / Enter | Cancel |

For automation choose **one** explicit action after downloading:

```bash
sudo bash "$workdir/install.sh" --version v1.0.3 --update
sudo bash "$workdir/install.sh" --version v1.0.3 --reinstall
sudo bash "$workdir/install.sh" --version v1.0.3 --remove
```

--remove retains /usr/local/m-ui/data. Download the installer again and use --update to restore previous settings. Full removal with data is available via `sudo m-ui uninstall` (menu 13); the second prompt separately confirms data deletion. N retains it. Export a backup outside the installation directory before confirming full removal. Do not remove unrelated services or external TLS keys.

## Verification

```bash
sudo m-ui status
sudo systemctl is-active m-ui
sudo systemctl is-enabled m-ui
sudo /usr/local/m-ui/m-ui version
```

Use rc-service on OpenRC. Open the reported URL from another authorized device. Readiness is not a complete proxy traffic test. [LXC](LXC-EN) · [Remote access](Remote-Access-EN) · [Backup and rollback](Backup-Update-EN) · [Full SSH guide](https://github.com/Xenofan-git/M-UI-Fusion/blob/main/docs/INSTALL.en.md).
