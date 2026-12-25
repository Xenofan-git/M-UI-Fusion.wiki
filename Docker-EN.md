# M-UI Fusion in Docker

[Home](Home-EN) · [Русский](Docker-RU) · [Native Linux/LXC](Installation-EN)

### Requirements

- Debian/Ubuntu, Linux AMD64 or ARM64, Bash, and administrator access (root or sudo). Allow access to GitHub, GHCR and the distribution repositories, and leave room for the Docker image, persistent data and backups.
- On a minimal host the command below installs missing curl and CA certificates. The installer adds required utilities and Docker Engine (`docker.io` from signed distribution repositories), and enables and starts a newly installed service under systemd. It reuses a working local engine without upgrades, replacement or restarts. An unavailable or remote daemon is not replaced; restore a working local daemon and rerun. Compose is not required.
- The managed container is `m-ui-fusion` and the managed path is `/opt/m-ui-fusion-docker`. Native data at `/usr/local/m-ui` and old Compose volumes are not migrated automatically. If a running native or legacy Docker installation conflicts, use a separate host or VM rather than stopping a production service to experiment.

### One-command installation

This command uses the Docker asset from [v1.0.3](https://github.com/Xenofan-git/M-UI-Fusion/releases/tag/v1.0.3); use it once that release lists `docker-install.sh`. The installer pulls `ghcr.io/xenofan-git/m-ui-fusion:v1.0.3` for the host architecture, configures container autostart, and checks panel and Mihomo readiness before reporting success.

~~~bash
bash -c 'set -eu; export PATH="$PATH:/usr/sbin:/sbin"; admin=(); if ((EUID != 0)); then command -v sudo >/dev/null || { echo "Run as root or use an authorized sudo account" >&2; exit 1; }; admin=(sudo); fi; if ! command -v curl >/dev/null || { [ ! -s /etc/ssl/certs/ca-certificates.crt ] && [ ! -s /etc/pki/tls/certs/ca-bundle.crt ] && [ ! -s /etc/ssl/cert.pem ]; }; then . /etc/os-release; case "$ID" in debian|ubuntu) ;; *) echo "Install curl and CA certificates with your package manager" >&2; exit 1;; esac; "${admin[@]}" apt-get -o Acquire::Retries=3 -o DPkg::Lock::Timeout=120 update; "${admin[@]}" apt-get -o DPkg::Lock::Timeout=120 install -y --no-install-recommends --no-upgrade --no-remove curl ca-certificates; fi; f=$(mktemp); trap "rm -f -- $(printf %q "$f")" EXIT; curl -fsSL --proto "=https" --proto-redir "=https" --retry 3 https://github.com/Xenofan-git/M-UI-Fusion/releases/download/v1.0.3/docker-install.sh -o "$f"; bash -n "$f"; "${admin[@]}" bash "$f"'
~~~

Record the full URL and new credentials in a password manager. Do not copy the full summary or unsanitized Docker logs into public discussions. To verify the script before running it, download both published files into a private directory:

~~~bash
umask 077
workdir=$(mktemp -d)
cd "$workdir"
base=https://github.com/Xenofan-git/M-UI-Fusion/releases/download/v1.0.3
curl -fsSL --proto '=https' --proto-redir '=https' --retry 3 "$base/docker-install.sh" -o docker-install.sh &&
curl -fsSL --proto '=https' --proto-redir '=https' --retry 3 "$base/DOCKER-SHA256SUMS" -o DOCKER-SHA256SUMS &&
grep -E '^[0-9a-f]{64}  docker-install\.sh$' DOCKER-SHA256SUMS | sha256sum --strict -c - &&
bash -n docker-install.sh
~~~

Only run the following installer commands after checksum and syntax verification succeeds. Omit sudo when running as root.

### Update, reinstall and removal

Rerun the quick command to open the existing-installation menu. For automation, select exactly one action:

| Action | Command | Result |
| --- | --- | --- |
| Update | `sudo bash docker-install.sh --update` | Retains settings and existing Mihomo. Backs up the installation; restores its previous state if the candidate is not ready. |
| Clean reinstall | `sudo bash docker-install.sh --reinstall` | Backs up the previous data and starts with clean state. Save the new URL and credentials. |
| Remove and retain data | `sudo bash docker-install.sh --remove` | Removes the managed container, not its persistent data, core or backups. |
| Restore after removal | `sudo bash docker-install.sh --install` | Re-creates the managed container with the retained settings and core. |
| Cancel | `sudo bash docker-install.sh --cancel` | Does not perform the installation operation. |

`sudo bash docker-install.sh --purge` deletes managed installation data only after separate explicit confirmation. Copy anything you intend to keep, including backups, **outside the managed directory first**. Removal is not meant to delete Docker Engine, system dependencies, unrelated containers, images or volumes. Do not use `docker system prune` or `docker compose down -v` as normal removal steps.

The Docker panel’s update button checks the published panel binary for its architecture. It does not compare unrelated image layers or run the native systemd installer. Apply a container update from the host with `--update`. Never mount the host Docker socket into the panel for this purpose.

### Persistent storage, backup and recovery

| Host path | Contents |
| --- | --- |
| `/opt/m-ui-fusion-docker/data` | Credentials, subscriptions, inbound and outbound settings, routing, DNS, Sniffer, monitor/Watchdog settings, and files or logs the panel writes here. |
| `/opt/m-ui-fusion-docker/core` | The persistent Mihomo binary, retained during normal updates. |
| `/opt/m-ui-fusion-docker/backups` | Operation snapshots, not a substitute for off-host backups. |

For a separate backup, stop your managed container, create a permissions-preserving archive of `data` and `core`, validate it with `tar -tzf`, and restart the container if it was previously running. Keep an access-controlled copy off-host; it can contain passwords, subscriptions and private keys. To restore, use only a trusted archive containing `data/` and `core/`. Stop the managed container, unpack the archive into a staging directory, verify `data/state.json` and `core/mihomo`, preserve the current directories separately, and replace them with the restored directories. If the container had been removed, run `--install` after restoring the directories. Otherwise start the container and confirm the original URL, login and Mihomo readiness. Do not extract untrusted archives as root.

TLS certificates and keys persist automatically only when they are stored under a persistent directory reachable **inside** the container, for example `/opt/m-ui/data/certs/`. Host-only paths do not work in panel settings. Back up external certificates, custom bind mounts and Docker-driver logs separately; do not assume ad hoc mounts will survive managed replacement.

### Management and network access

~~~bash
sudo docker ps --filter 'name=^/m-ui-fusion$'
sudo docker inspect --format '{{.State.Status}} {{.HostConfig.RestartPolicy.Name}} {{.Image}}' m-ui-fusion
sudo docker logs --tail 100 m-ui-fusion
sudo docker restart m-ui-fusion
~~~

The installer uses host networking. Panel, inbound and subscription listeners bind real ports on the host. Avoid conflicts and remember that Docker does not hide these host-network listeners. From a trusted LAN or routed VPN use the configured address, port and full path from the installer, with a matching TLS name. For a loopback-only panel, use an SSH tunnel, for example `ssh -L 8443:127.0.0.1:PORT user@HOST` substituting the actual port. For public access use trusted TLS and explicit firewall rules. Do not expose a plain HTTP panel or unauthenticated proxy on the internet. The `unless-stopped` restart policy respects a deliberate manual stop.

Docker inside LXC depends on the outer host’s kernel and permitted namespace, cgroup, networking and storage capabilities. This installer does not grant privileges or modify Proxmox/LXC settings. If Docker cannot run in LXC, use a VM or the native Linux/LXC installer. TUN and transparent routing are outside the base Docker configuration; do not weaken the container for ordinary HTTP/SOCKS5/Mixed listeners.

[Remote access guide](https://github.com/Xenofan-git/M-UI-Fusion/wiki/Remote-Access-EN) · [Native installation](https://github.com/Xenofan-git/M-UI-Fusion/wiki/Installation-EN).

**TProxy v1.0.3:** native Linux only; not supported in Docker. Do not weaken container isolation. [Guide](TProxy-EN).
