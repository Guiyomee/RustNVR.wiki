# Accounts and security

[Français](FR-Comptes-et-securite)

## Accounts

**Settings → Users** (administrators):

| Role | Can |
|---|---|
| **Administrator** | everything: cameras, storage, settings, accounts |
| **Viewer** | watch: live view, recordings, events, pictures, exports; change nothing |

- Passwords of at least 8 characters, hashed (Argon2); 30-day cookie
  sessions; changing a password closes the other sessions.
- Five failed attempts block an address for 15 minutes (20 for an account,
  from all addresses together).
- Everyone changes their own password from their profile menu.
- Scripts can use HTTP Basic authentication with an account.

A viewer **has no Cameras or Storage page, nor the settings**: their Settings
are only the appearance (theme, language) and their password, and the server
also refuses to give them the settings. *(Since 2026.11.07.)*

### Rights per camera *(since 2026.11.07)*

A viewer can be limited to some cameras: Settings → Users → the **Every
camera** button of their account → « Only the ticked ones ». The other
cameras **do not exist** for them: no live view, recordings, events,
pictures or exports. The change applies at once, without signing in again;
a live view already open on a camera taken away closes within seconds.

### Account activity *(since 2026.11.07)*

**Settings → Account activity** (administrators): who signed in, from which
address, the refused sign-ins, and who changed what (settings, cameras,
accounts, exports), with the time and the result. Plain views are not
recorded. Kept 180 days.

## HTTPS

On by default with Docker and the install scripts, with a **self-signed**
certificate made for the machine's address. The browser warns once: compare
the fingerprint it shows with the one in the log (« HTTPS enabled …
sha256= »). Other names (VPN address, DNS name): `tls_names` in
`config.toml`. A real certificate: `tls_cert` and `tls_key`, or a reverse
proxy.

## Behind a reverse proxy (Nginx Proxy Manager, Caddy…)

For a domain name and a Let's Encrypt certificate:

| Nginx Proxy Manager | Value |
|---|---|
| Scheme | `https` (RustNVR's self-signed certificate is accepted) |
| Forward Hostname / IP, Port | the address of RustNVR, `8080` |
| **Websockets Support** | **ticked**: the live view and the real-time state need it |
| SSL | Let's Encrypt, Force SSL |

Then **declare the proxy to RustNVR**, otherwise five failed attempts from
anyone would block everyone behind the proxy. In `config.toml`, section
`[web]`, then restart:

```toml
trusted_proxies = ["192.168.1.5"]
```

The « Low latency » live view (WebRTC) does not go through a proxy: it needs
a direct UDP path (local network or VPN).

## Secrets

- The passwords of the cameras, MQTT and storage are in the `*.ui.toml`
  files next to `config.toml`, readable by their owner only; they can also
  come from environment variables (`password_env`).
- The log never shows a password, nor a full camera address
  (`rtsp://host:port` only), nor a webhook address.
- The API never returns the RTSP paths nor the credentials of the cameras.

**Do not expose RustNVR on the Internet without HTTPS and strong
passwords**; a VPN (WireGuard, Tailscale) stays the safest.
