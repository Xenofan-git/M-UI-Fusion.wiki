[Home](Home-EN) · [Русский](Quick-Start-RU)

# First setup from scratch

This guide assumes M-UI Fusion is installed but has no user-configured connections. It creates a local Mixed inbound, an authorized outbound or provider subscription, automatic server selection and routing. Use only authorized networks.

## 1. Sign in

Open the complete installation URL and sign in. In Overview confirm Mihomo is running. Start it if needed. The example server IP is 192.168.1.50 and inbound port 2090; replace both. The inbound port is not the admin panel port.

## 2. Create a Mixed inbound

Open Inbounds and add a listener. Name it LAN-Mixed, select mixed (HTTP and SOCKS5 on one port), choose the actual assigned LAN IP and free port 2090. Use 127.0.0.1 for host-only testing. Configure client authentication using the editor; restrict access to authorized clients and firewall rules. Save/apply and restart the core if requested. Check listeners with sudo ss -lntp. Do not expose unauthenticated public proxies.

## 3. Add outbounds

**Single server:** In Mihomo Settings → Outbounds add a proxy from your authorized provider's share link or fill the protocol fields with actual provider values. Name it My-Proxy. Save/apply and test latency if available. A group is optional for one node.

**Provider subscription:** In Mihomo Settings → Subscriptions select Add balancer from subscription. Enter source/group names (Provider / PROXY-GROUP) and URL. Fetch nodes, select members and avoid restrictive filters during first setup. Choose URL Test for automatic latency-based selection, Fallback for priority-order failover or Select for manual selection. Enable scheduled refresh if wanted (1440 minutes default for new sources). Save/apply. Poll the group and verify at least one node is available. Keep subscription URLs secret.

## 4. Optional manual balancer

For several individual outbounds create PROXY-GROUP in Mihomo Settings → Balancers. Select URL Test or Fallback, add members using Add Outbound, apply and save. Use initial test settings unless you have a reason to change them. Avoid adding DIRECT as a proxy-group member unless intended. Skip if a subscription group already exists.

## 5. Routing rules

Open Routing Rules. First match wins; keep one final MATCH. For selected authorized services through a proxy and everything else direct:

| Order | Condition | Outbound |
|---|---|---|
| 1 | Category/domain/IP list for selected service | PROXY-GROUP or My-Proxy |
| 2 | MATCH | DIRECT |

Add a list rule, enter the actual domain without scheme/path/port (example.com is illustrative; full: matches exactly), choose the existing outbound/group, save above MATCH. Set MATCH to DIRECT, then main Save and apply/restart when requested.

For the inverse policy use a trusted list → DIRECT followed by MATCH → PROXY-GROUP. Verify connectivity and avoid routing the server's own management into a loop. Select GeoSite/GeoIP categories from installed databases; list entries use OR. Rules apply only to traffic already entering Mihomo; they do not capture all LAN traffic automatically.

## 6. Configure a client

In an HTTP/SOCKS5-capable client enter actual server IP, inbound port and credentials. Use remote name resolution for SOCKS5 when needed. OS HTTP settings may not cover every app. Router integration depends on its supported proxy and client policy features.

Example from a client with access to an unauthenticated test listener:
```bash
curl --proxy socks5h://192.168.1.50:2090 --max-time 15 https://example.com/ -o /dev/null -w '%{http_code}\n'
```

For a Mixed inbound with authentication (run interactively in a terminal):
```bash
curl --proxy socks5h://192.168.1.50:2090 --proxy-user 'PROXY_USER' --max-time 15 https://example.com/ -o /dev/null -w '%{http_code}\n'
```
Replace PROXY_USER with the proxy username and use your actual address and port. curl prompts for the password separately; do not put it in the command.

A response alone does not establish route choice: inspect Mihomo connections/logs for a direct and a proxy-routed request, compare with a direct baseline and optionally verify egress IP through an authorized service.

## 7. Optional monitoring

Enable Smart Health in Mihomo Settings, start with 180/60/10-second defaults, select reachable controls, save and restart when required. Enable Watchdog in Basics if desired. Neither proves all client traffic works.

## 8. Back up the working setup

Export a panel backup; record the panel/inbound addresses, groups and rule order. Test one change at a time. If the panel opens but traffic fails, check core, inbound bind, port, authentication and firewall. If only proxy traffic fails, inspect the node/group and matching rule. For all-node failures, check host connectivity separately.

[Connections](Connections-EN) · [Subscriptions](Subscriptions-EN) · [Balancers](Balancers-EN) · [Routing](Routing-EN).
