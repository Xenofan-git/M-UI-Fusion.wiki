[Home](Home-EN) · [Русский](TProxy-RU)

# TProxy Settings

TProxy Settings follows Mihomo Settings and is off by default. Select a
dedicated private LAN/Wi-Fi interface and IPv4 subnet on native root Linux
with nftables TProxy, ip, nft and ss. Uplinks and known VPN interfaces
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
