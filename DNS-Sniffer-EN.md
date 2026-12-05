[Home](Home-EN) · [Русский](DNS-Sniffer-RU)

# DNS and native Mihomo Sniffer

DNS resolves names; routing rules select outbounds. Smart Health DNS control requests are separate availability probes, not client DNS configuration.

## DNS and Basics

Basics exposes core behavior, IPv6, direct IP preference, test URL, statistics, logs and basic routing. Advanced DNS behavior depends on the installed core and applied YAML; use supported editor settings and inspect the resulting config. Do not copy HydraRoute/Xray DNS options without conversion. The panel does not automatically configure OS, router or client DNS.

For remote name resolution in a SOCKS5 request, curl can use socks5h instead of socks5. This tests that listener, not every app. Compare host DNS resolution and a real proxy request when diagnosing. No-Resolve is a routing rule option, not a DNS repair.

## Sniffer

Open **Mihomo Settings → Basics → Sniffer**. Legacy installations default to disabled. Options:
- HTTP: 80, 8080–8880;
- TLS: 443, 8443;
- QUIC: 443, 8443;
- Force DNS Mapping, Parse Pure IP, Override Destination.

Initial enable defaults to all three protocols, force DNS mapping and pure-IP parsing; override destination is off. Sniffer extracts available destination metadata, not encrypted TLS content. Enable destination override only when its impact is understood. Disabled Sniffer emits no extra YAML block; enabling without any protocol is rejected.

Settings are stored in mihomoBasics.sniffer in state.json and rendered into config.yaml without a watcher or secondary service. Save, apply and validate real traffic. [Sniffer source documentation](https://github.com/Xenofan-git/M-UI-Fusion/blob/main/docs/sniffer.md).
