[Home](Home-EN) · [Русский](Subscriptions-RU)

# Outbound subscriptions

Provider URL subscriptions import proxy nodes; they are different from subscriptions issued to clients.

## Add a source

In **Mihomo Settings → Subscriptions** manage sources. To create a subscription balancer, choose Add balancer from subscription, set group/source names and URL, fetch nodes, apply filters, choose members/type and save. Supported imports include recognized Clash/Mihomo YAML with proxies, supported share-link lists and Base64 lists. Keep subscription URLs private; they may contain credentials.

Sources can be independent and multiple sources can feed a single group. The source card shows last refresh, status and node count. Refresh manually or enable scheduled refresh. New subscriptions default to **1440 minutes**; valid range 5–10080 minutes. Existing intervals are retained.

## Filters and synchronization

Keep only and Exclude filter node names; country flags match name markers, not verified IP geolocation. Preview results before saving. Manually excluded group members stay excluded on refresh.

Synchronization adds new nodes and removes vanished members from that source without changing manual members or other sources. Failed/empty/invalid refreshes retain working configuration, with retries independent of the regular interval. Generated YAML is validated before application.

## Troubleshooting

Check URL validity and provider reachability on download errors; format and filters on empty imports; source linkage and exclusions when a node is missing from a group. If refresh fails, fix the cause instead of deleting the working nodes. Check rule/group dependencies before deleting a source.

[Balancers](Balancers-EN) · [Outbounds](Connections-EN) · [Client subscriptions](Client-Subscriptions-EN).
