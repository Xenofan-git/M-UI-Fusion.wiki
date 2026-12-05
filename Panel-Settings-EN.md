[Home](Home-EN) · [Русский](Panel-Settings-RU)

# Panel settings and security

**Panel Settings → General** manages listen address, port, path, language, sessions, display settings and TLS. Labels depend on language. Save changes and restart the panel when required. Record the new URL before closing the old tab.

## Authentication

Change credentials in the authentication tab using current credentials. Initial generated credentials are printed once; the stored password is hashed. If lost, use authorized SSH access and `sudo m-ui reset-credentials`; use `sudo m-ui reset-path` for a lost path. Keep passwords, tokens and secrets out of screenshots.

## Safe access

Fresh 0.0.0.0 binding permits access through eligible interfaces but does not create public reachability. Current builds restrict HTTP access to private/local and routed private VPN clients; a public-class client requires TLS. Forwarded headers do not grant access. Use TLS and actual ACL/firewall controls. Keep the Mihomo API, state.json and keys private.

- Preserve the previous address and credentials before updates.
- Use unique administrative passwords.
- Do not expose unauthenticated proxy listeners to the public.
- Configure certificates using [TLS management](Remote-Access-EN).
- Keep and verify backups.

Client subscriptions and Multi-control use separate paths/settings; see [client subscriptions](Client-Subscriptions-EN).
