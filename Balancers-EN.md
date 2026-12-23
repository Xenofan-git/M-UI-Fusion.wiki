[Home](Home-EN) · [Русский](Balancers-RU)

# Balancers and filters

Manual groups live in **Mihomo Settings → Balancers**, subscription-managed groups and sources in **Subscriptions**. Both generate native Mihomo proxy-groups. Outbounds contains individual nodes.

| Type | Behavior |
|---|---|
| URL Test (url-test) | Select an available node by latency and tolerance |
| Fallback | First available member in priority order |
| Load Balance | Distribute connections according to Mihomo strategy |
| Select | Manual selection |

Configure test URL, interval, timeout, tolerance or strategy as applicable. One test URL's latency is not throughput or a guarantee of other services.

## Manual group

Create a named group/type and select members using Add Outbound. The table shows selected members, not every outbound. Other groups/built-in policies can be members, but cyclic dependencies are invalid. Apply to configuration and Save. Unsaved new groups have no core API results.

## Subscription group

Create or edit a subscription balancer and link one or more sources. The table contains linked source nodes. Filter by name, country, protocol or availability. Keep only/Exclude filters and manual exclusions control membership. Flags use local SVGs and name markers, not geolocation. Save source settings separately when editing its refresh parameters.

## Testing and actual selection

Poll servers streams checks of saved members via local Mihomo API and can be stopped. Online status uses proxy checks, not ICMP. The table shows separate ICMP ping and proxied delay; missing ICMP does not make a proxy unhealthy. For fallback groups, reorder priority with one-step arrows; Primary marks the preferred first member. Current outbound is the running core's now value for URL Test/Fallback/Select; Load Balance may have no single current outbound. A failed latency test does not erase the active name.

Smart Health may replace the native schedule for eligible groups. See [Smart Health](Smart-Health-EN). Assign a group through routing rules; creating it does not automatically redirect traffic.

[Subscriptions](Subscriptions-EN) · [Routing](Routing-EN).

Since v1.0.2, selected SOCKS5 nodes can have independent intervals in [Smart Health Monitor](Smart-Health-EN).
