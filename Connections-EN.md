[Home](Home-EN) · [Русский](Connections-RU)

# Inbounds and outbounds

## Inbounds

An inbound listener accepts client connections. In Inbounds create a listener, set a unique name, protocol, listen address, free port, transport and authentication. Available types depend on Mihomo: mixed, socks, http, shadowsocks, snell, vmess, vless, trojan, hysteria2, tuic, anytls, mieru and other editor-supported types. Use the actual protocol fields offered by the editor and validate with the installed core.

For a LAN proxy select Mixed (HTTP + SOCKS5), an assigned LAN IP, free port and suitable client authorization. Configure clients with the inbound port, not the web admin port. Example for an existing local unauthenticated listener:
```bash
curl --proxy socks5h://127.0.0.1:2090 --max-time 10 https://example.com/ -o /dev/null -w '%{http_code}\n'
```
Replace the illustrative address/port. Never expose an unauthenticated listener publicly.

Depending on protocol, add clients, set traffic and expiry limits, enable/disable clients, view statistics and export links/QR. Single-secret listeners differ from multi-user protocols. Align TLS/Reality and other transport parameters at both ends; an editor field does not guarantee support in older cores.

## Outbounds

Open **Mihomo Settings → Outbounds**. Add a proxy or import a supported share link/YAML. Names must be unique and not collide with groups or built-in policies. Enter the provider's actual VLESS/VMess/Trojan/SS parameters. WireGuard, OpenVPN and other supported types also have dedicated fields. Do not guess keys, TLS or transport settings.

DIRECT follows host routing; REJECT refuses traffic. Outbounds shows individual nodes; groups belong in Balancers or Subscriptions. Test an individual node before using it in a group and routing rule.

## Apply and verify

Save the editor and main configuration, restarting Mihomo when requested. Verify core startup and real client traffic through the selected inbound. ICMP ping, proxied HTTP latency and client traffic are different measurements. Reassign dependent rules/groups before removing a referenced outbound.

[Balancers](Balancers-EN) · [Routing](Routing-EN) · [Diagnostics](Diagnostics-EN).
