[Home](Home-EN) · [Русский](TProxy-RU)

# TProxy Settings

TProxy Settings follows Mihomo Settings and is off by default. Select a
dedicated private LAN/Wi-Fi interface and IPv4 subnet on native root Linux
with nftables TProxy, ip, nft and ss. Uplinks are excluded in the standard mode; the explicit one-interface topology below is an exception. Known VPN interfaces
are excluded. Choose all clients or specific MAC addresses. First enable
restarts Mihomo; existing routing and groups are reused.
The internal listener is loopback-only (17893). Selected clients'
external TCP/UDP IPv4 flows are intercepted; local addresses and
Tailscale are excluded. External IPv6 and other non-proxied external
traffic are blocked while rules are installed. Local DHCP-provided DNS
is unchanged; external IPv4 DNS queries are intercepted. This is not a
DNS-leak guarantee or IPv6 tunneling, nor a guarantee of no brief window
before rule restoration during system startup. Policy routing is limited to the ingress LAN interface; reverse-path checks and sysctls are unchanged. Disable TProxy before switching interfaces. Randomized MAC addresses
must be refreshed. Verify real client connectivity.

Disable removes only the owned nftables table and exact policy entries.
Disable before an older binary rollback; if necessary stop the panel and
run `/usr/local/m-ui/m-ui tproxy-stop --data-dir /usr/local/m-ui/data`.
Imported backups restore the selection disabled. Docker and non-Linux
platforms are not supported.

[Routing](Routing-EN) · [Balancers](Balancers-EN).


## New in v1.0.3: single-cable LAN/WAN and failover

If clients and modem share one Ethernet interface, explicitly enable
Single-cable LAN/WAN, choose the private subnet and modem gateway.
The modem's DHCP must advertise the M-UI device IP as the client gateway.
Disable ICMP redirects persistently for all and the ingress interface.
Do not connect a second cable between the same L2 segments without
separating them. Configure physical WANs and egress bindings independently;
M-UI does not change host routing, DHCP or SIM settings.

To expose WAN modes, provide wanOptions associations of existing
outbounds to physical interfaces through the authenticated /api/tproxy
(manual, auto-primary). The automatic fallback group tests the configured
URL with its interval and timeout, and returns to the primary link once
it recovers. M-UI reconciles category routing every second. These checks
are independent from per-SOCKS5 checks in Smart Health Monitor.

## Individual client route

Under All clients, add a MAC address and friendly client name, then
choose the current interface/global rules, a balancer, a standalone
outbound or Direct. Save TProxy. The MAC must be visible on the LAN
interface; IP changes do not affect identity. A delegated WAN applies
the delegate's policy, and local exceptions return on failback to the
local WAN. The grouped picker is theme-aware.

[Full guide and API example](https://github.com/Xenofan-git/M-UI-Fusion/blob/main/docs/TPROXY.md).
