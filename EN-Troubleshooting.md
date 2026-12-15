# Troubleshooting

[Français](FR-Depannage)

## The logs

| Installation | Command |
|---|---|
| Docker | `docker compose logs -f` |
| Service, LXC | `journalctl -u rustnvr -f` |
| Interface | **Settings → Logs** (administrators), live |
| Resource use | **Settings → Statistics** *(since 2026.11.12)*: processor, memory, graphics chip and bit rate over 1 h, 24 h or 7 days, for RustNVR and each camera, with the peaks and their time |

More details: `RUST_LOG=debug`.

## A camera stays « offline »

- **Test the connection** in its form gives the reason: `401` (user name or
  password), `404` (RTSP path unknown to the camera), timeout (address,
  network).
- **Error 500 at SETUP**: the camera accepts no more connections. Stop the
  other software reading it (Frigate, a second RustNVR, the maker's app), or
  give it RustNVR's [RTSP republication](EN-Cameras#rtsp-republication).
- With Docker on a « bridge » network, check that the container reaches the
  camera; the host network (the default) avoids the problem.
- `rtsps://` (encrypted RTSP) is not supported: use `rtsp://`.

## The live view does not show

- Stuck on « Connecting to the live view… » behind a reverse proxy: tick
  **Websockets Support** (Nginx Proxy Manager).
- **H.265 camera**: many browsers do not decode it; RustNVR converts to H.264
  when FFmpeg is there (a few seconds of wait in playback). A graphics card
  given to RustNVR speeds the conversion up.
- « Low latency » (WebRTC) fails: it needs a direct UDP path (local network or
  VPN); the standard live view always works.
- **iPhone**: the live view needs iOS 17.1 or later (since 2026.12.02;
  before, no live view on iPhone). Not tried yet in the Home Assistant app.

## Behind a reverse proxy

- « Refused before reaching RustNVR » (before 2026.12.01: « HTTP error
  403 ») on a deletion or a change: a security middleware of the proxy
  blocks the PUT, PATCH or DELETE methods (CrowdSec AppSec, Coraza or
  ModSecurity with the OWASP rules, which only allow GET, HEAD, POST and
  OPTIONS by default). Add `PUT PATCH DELETE` to the allowed methods
  (`tx.allowed_methods` of the OWASP rules), or remove that middleware from
  RustNVR's router. Direct access through `http://IP:8080` confirms that the
  proxy is the cause.

## The NAS

- « Storage degraded »: the share is not mounted, read-only, or not
  answering. Recording goes on on the local disk and back to the NAS when it
  returns.
- Mount the share in the system (fstab; `soft` option for NFS), give the
  folder to RustNVR's account (Docker: `chown -R 1000:1000`), and tick
  « Network share must be mounted ».
- The segment being written when the NAS fails is lost.

## Detection

- Nothing triggers: is FFmpeg installed (« not available » in the
  interface)? Is detection on in the camera's Detection tab, and not paused
  for all cameras?
- Too many alerts (shadows, foliage, rain): lower the sensitivity, draw
  zones, add AI with « Person » only, or a stricter threshold at night.
- An object that stops is no longer detected after ≈ 1 s: that is how motion
  detection works.

## Lost password

```sh
docker exec rustnvr rustnvr reset-password -c /config/config.toml
sudo runuser -u rustnvr -- rustnvr reset-password -c /etc/rustnvr/config.toml
pct exec <ctid> -- runuser -u rustnvr -- rustnvr reset-password -c /etc/rustnvr/config.toml
```

A new password for `admin` is drawn at random and shown; `--user name` for
another account. The two-step login of the account is removed too *(since
2026.11.10)*: useful if the phone is lost.

## Known limits

- Sound: AAC and G.711 only; others (G.726, G.722…) are recorded without
  sound.
- B-frames: the segment is cut (no reordering).
- S3 and SFTP: finished segments are uploaded, without playback from the
  remote side nor retention there.
- The network (address, HTTPS) and the cameras of `config.toml` are only set
  in `config.toml`.

Up-to-date list: [README](https://github.com/Guiyomee/RustNVR#known-limits).
Still stuck? Open an [issue](https://github.com/Guiyomee/RustNVR/issues)
or a thread in the « aide » channel of the [Discord](https://discord.gg/6aDKTM6pXY),
with the log lines (they contain no password).
