[Home](Home-EN) · [Русский](Routing-RU)

# Routing and Geo databases

Open **Mihomo Settings → Routing Rules**. Rules are evaluated top to bottom; the first match selects the outbound. Keep one final MATCH. Disabled rules are skipped; adjust priority and switches. MATCH is not an ordinary intermediate rule.

## List editor

Categories, domains and IP lists combine conditions with OR in a single rule targeting one outbound. Enter one GeoSite/GeoIP category per line. The selector reads installed GeoSite.dat/GeoIP.dat; use geosite: or geoip: to disambiguate. Do not reference nonexistent categories.

Example domain/IP field:
```text
example.com
full:api.example.com
192.0.2.0/24
192.0.2.7
2001:db8::/32
```
A domain includes subdomains; full: matches exactly; a single address means /32 or /128. These are documentation examples. Generated AND(OR(...)) matches any list element. Existing advanced AND expressions retain their original format. No-Resolve affects DNS resolution for IP-rule matching, not DNS globally.

## Example policy

1. Trusted domain list → DIRECT.
2. Chosen category → existing proxy group.
3. MATCH → desired default policy.

Use actual group names/categories. Save and apply, then test real traffic and the selected outbound.

## Geo data

Use the panel's GeoIP/GeoSite/MetaDB update functions. Retain verified data and check categories after refresh. Do not assume Xray and Mihomo databases are interchangeable. DIRECT follows host routes; panel rules do not automatically switch router WANs or intercept all LAN traffic.

[DNS and Sniffer](DNS-Sniffer-EN) · [Balancers](Balancers-EN).

## Transparent routing

For native Linux v1.0.3 see [TProxy settings](TProxy-EN). Off by default.
