[Home](Home-EN) · [Русский](Diagnostics-RU)

# Diagnostics and logs

Overview shows CPU, RAM, disk, traffic and connections; Mihomo Settings shows logs, group tests, Smart Health and Watchdog.

```bash
sudo systemctl status m-ui --no-pager
sudo journalctl -u m-ui --since '1 hour ago' --no-pager
sudo ss -lntp
df -h
```

On OpenRC use rc-service m-ui status and service logs.

## Persistent diagnostics

/usr/local/m-ui/data/health-diagnostics.jsonl stores JSON Lines with at, kind and data. Four MiB active file plus three rotations (up to 16 MiB). System samples every 60 seconds, separate core lifecycle, health and watchdog events. Structured records contain states and aggregates, not proxy addresses, URLs, credentials or payloads. Queue overload may drop records (dropped marker); crash durability is not guaranteed.

```bash
sudo ls -lh /usr/local/m-ui/data/health-diagnostics.jsonl*
sudo tail -n 10 /usr/local/m-ui/data/health-diagnostics.jsonl
```

health_cycle: cycle results; health_mode: transitions; watchdog_check: local checks; watchdog_recovery: recovery attempts; sample: system metrics. Correlate timestamps, rotation and reboots. Warning counts are not outage counts.

Check panel, core/API/config, direct host versus real client request, DNS, routes, WAN and group. Simultaneous failures suggest a common dependency, not proof of cause. Temporary external Watch Log v2/v3 lab collectors are not shipped. Redact secrets and personal data before sharing logs.
