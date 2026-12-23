[Home](Home-EN) · [Русский](Smart-Health-RU)

# Smart Health Monitor

Adaptive monitoring checks eligible group members and external controls. In Mihomo Settings → Smart Health enable it, choose intervals and controls, save, and restart Mihomo if requested. Disabled by default.

| Mode | Default | Condition |
|---|---:|---|
| Normal | 180 s | Available checked members |
| Degraded | 60 s | No available members but a control responds |
| Offline | 10 s | Neither available members nor responsive controls |
| Core unavailable | 10 s | Core probes unavailable |
| Unknown | 60 s | No reliable result yet |

Normal range 30–3600 s; degraded at least 10 s and no greater than normal; offline at least 5 s and no greater than degraded. Probe execution adds to cycle duration. Startup has a short retry interval.

## Controls

Choose independent public resources: HTTPS HEAD 443, DoH 443 /dns-query, DoT 853, Do53 UDP/TCP 53. Catalog up to 32 entries. Enter public domain/IPv4 without scheme/path/port; specify TLS hostname for IP-based TLS checks. Private addresses are rejected. Probes use IPv4 and host routing without proxy environment; actual routing depends on OS/gateway. TLS is verified; successful controls may shorten subsequent probes.

## Reading status

Mode, healthy members, groups, controls and last/next times are shown. A node may appear in multiple groups. Eligible groups get adaptive scheduling in generated YAML, retaining saved native intervals. Nonstandard group settings may be excluded. Available members restore normal scheduling. Zero healthy members with a responsive control does not prove WAN failure. Test actual client traffic independently. [Watchdog](Watchdog-EN) · [Diagnostics](Diagnostics-EN).

## SOCKS5 check priority (v1.0.2)

1. Add a SOCKS5 under **Outbounds**, including the correct server, port, authentication and UDP option as applicable.
2. Enable Smart Health Monitor under **Mihomo Settings**.
3. Expand **SOCKS5 check priority** and enable its switch.
4. Click Add SOCKS5, select an existing tag and set 5–3600 seconds (e.g. 15). Add only desired tags and Save monitor settings.
5. Check health and last/next probe times. Remove an entry to restore the normal schedule; disabling priority retains chosen values.

Duplicate tags are prevented; Add is disabled when every SOCKS5 is selected. All other outbounds retain the adaptive schedule (default 180/60/10 s). Independent checks are limited-concurrency real proxied requests and do not restart Mihomo; timing depends on probe duration. This is not ICMP or a separate UDP check. In fallback groups, arrange priority; Primary denotes preferred first member while Current outbound reflects actual selection. A routing rule must assign the group.
