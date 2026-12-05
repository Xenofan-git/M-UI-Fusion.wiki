[Home](Home-EN) · [Русский](Overview-RU)

# Overview and architecture

M-UI Fusion manages Mihomo configuration, client listeners, provider nodes, policy groups, routing rules and diagnostics in one web interface. It can run on a Linux server, a home proxy gateway, a VPS or ARM board. It is not a complete router replacement or an Xray panel.

## Traffic path

```text
Client → inbound listener (HTTP/SOCKS5/Mixed or other protocol)
       → Mihomo: first matching rule
       → individual outbound / group / DIRECT / REJECT
       → destination
```

The panel persists state, renders native Mihomo YAML and manages its own core through a local API. The browser uses the panel API, not an exposed Mihomo controller. Subscriptions supply nodes, groups select them, and rules direct connections. DIRECT follows the host's network routing; it does not force a particular SIM or WAN.

## Interface

- **Overview:** CPU, memory, disk, traffic, connections and core status.
- **Inbounds:** listeners, clients, protocol settings, limits and traffic.
- **Mihomo Settings:** Basics, Outbounds, Balancers, Subscriptions, Routing Rules, Smart Health and configuration controls.
- **Panel Settings:** listen address, path, authentication, TLS and client subscription settings.

Save in each editor and use the main Save button when required; restart Mihomo when requested to apply changes. Refresh data reads current state; Update panel checks releases.

## Standard Linux paths

| Path | Purpose |
|---|---|
| /usr/local/m-ui/m-ui | Panel executable |
| /usr/local/m-ui/mihomo | Bundled core |
| /usr/local/m-ui/data/state.json | Persistent state and secrets |
| /usr/local/m-ui/data/config.yaml | Generated configuration |
| /usr/local/m-ui/data/backups/ | Configuration snapshots |
| /usr/local/m-ui/data/health-diagnostics.jsonl | Structured diagnostics |
| /etc/systemd/system/m-ui.service | systemd unit |
| /usr/local/bin/m-ui | Management command |

Do not edit generated YAML concurrently with the panel. Keep backups private. See [backups](Backup-Update-EN) and [diagnostics](Diagnostics-EN).
