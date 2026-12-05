[Home](Home-EN) · [Русский](Client-Subscriptions-RU)

# Client subscriptions and Multi-control

Provider node imports differ from subscriptions issued to clients. Panel Settings includes client subscription paths, optional separate port, tokens and templates. Export formats depend on protocol/client compatibility.

Create a working inbound and client; verify reachability and matching transport/TLS; configure subscription options if needed; use the actual generated link for the compatible client and test real traffic. Do not guess paths/tokens or publish personal links. Templates produce client configuration, not server listeners.

## Multi-control

Inherited trusted-peer functionality includes node identity, pairing, inbound sync and cross-panel subscriptions. Configure only when multiple panels are needed. Use the actual peer URL, verified TLS and UI-generated pairing token. Verify peer status/permissions before synchronization. Do not pair untrusted panels or copy identities without a migration plan. Settings synchronization does not guarantee network reachability or external certificate portability. Back up both sides first.

For a single LAN proxy these features are optional; start with [First setup](Quick-Start-EN).
