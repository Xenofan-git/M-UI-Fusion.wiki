[Home](Home-EN) · [Русский](Remote-Access-RU)

# TLS, Tailscale and remote access

LAN/VPN: bind 0.0.0.0 or assigned reachable IP and use the complete URL. Private access: bind 127.0.0.1 and use SSH forwarding. Public access: valid HTTPS certificate, DNS/routes and permitted ports. Existing binding is retained on updates unless explicitly changed. The installer does not configure Tailscale, port forwarding or firewalls.

## SSH forwarding
```bash
ssh -N -L 127.0.0.1:34567:127.0.0.1:34567 USER@SERVER_IP
```
Replace host/user/ports. Open the complete panel path on 127.0.0.1:34567; add -p for nonstandard SSH port. HTTPS names must match certificates.

## TLS

Run `sudo m-ui ssl` for domain/IP issuance, existing key pair and supported renewal/management operations. Let's Encrypt requires proof of control; Cloudflare DNS option is available for domains. Protect private keys, verify renewal (short-lived IP certificates need particular care), do not disable certificate checks.

## Tailscale

Use actual reachable device IP/name or a configured subnet route. Check client reachability, DNS, port, ACL and bind. Loopback-only services need forwarding; Serve/reverse proxy and trusted Tailnet certificates require separate configuration and renewal. VPN connectivity alone is not proof of panel reachability. Restrict public HTTPS to authorized clients and keep the core API and unauthenticated listeners private.
