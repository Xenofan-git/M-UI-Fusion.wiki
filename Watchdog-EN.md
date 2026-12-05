[Home](Home-EN) · [Русский](Watchdog-RU)

# Mihomo Watchdog

Built-in protection of the locally managed core. Enable in Mihomo Basics; disabled by default. Checks the process and local API, not external websites.

- Checks every 10 seconds, accounting for startup.
- Recover after three consecutive unresponsive API checks; an exited process may recover sooner.
- Responding HTTP API errors are not freezes.
- At most three attempts in 10 minutes, at least 30 seconds apart.
- Verify applied config.yaml SHA-256 and validate with Mihomo before automatic recovery; unknown/changed configuration blocks recovery.
- Intentional core stop is respected.

States: disabled/stopped, starting/healthy, unresponsive/exited, api_error, cooldown, config_changed, recovering/recovery_failed. Inspect logs, disk, config and controller errors rather than disabling limits. Watchdog does not switch LTE, test every listener or guarantee client traffic. Use [Smart Health](Smart-Health-EN) for external availability and separate real client requests.
