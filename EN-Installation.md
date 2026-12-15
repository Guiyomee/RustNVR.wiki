# Installation

[Français](FR-Installation)

RustNVR runs on Linux x86-64 and, since 2026.11.11, on ARM 64-bit
(Raspberry Pi 4 and 5 on 64-bit Raspberry Pi OS, other ARM boards) with
Docker or Debian. Three ways to install it:

| Installation | For | Guide |
|---|---|---|
| **Docker** | a machine that already has Docker or Portainer; the simplest | [Docker](EN-Docker) |
| **Proxmox VE** (LXC container) | a Proxmox server: one command sets everything up | [Proxmox](EN-Proxmox) |
| **Debian / Ubuntu** (systemd service) | a mini-PC or a server, without Docker | [Debian / Ubuntu](EN-Debian) |

FFmpeg is recommended (motion detection, thumbnails, H.264 conversions): it
is in the Docker image and installed by the scripts. Without it, recording,
live view and playback work; the other features show as « not available ».

You need RTSP cameras in H.264 or H.265, ideally with a low-definition
**sub-stream** (the live view and detection are much lighter with it).

## First access

1. Open **`https://<server>:8080/`**. The certificate is self-signed: the
   browser warns once. Compare the fingerprint it shows with the one in the
   log (« HTTPS enabled … sha256= »), then accept.
2. Sign in with the **`admin`** account and the password given at install
   time (Docker: the one in `.env`; scripts: shown at the end).
3. **Cameras → Search the network** finds ONVIF cameras and offers their
   addresses; or **Add a camera** with its RTSP address. See
   [Cameras](EN-Cameras).
4. Choose where to record in **Settings → Storage**
   ([Recording and storage](EN-Storage)).

The interface is in English and French (Settings → General → Language),
and in Danish since 2026.12.02.
Since 2026.12.02, other languages can come from translation files: those
shipped with RustNVR show in the same list, under the name of their
language and with their translated share (a text not translated stays in
English). Until a language is chosen, the interface uses the browser's own
language when it exists, English otherwise. To try or write a translation, a
`lang/<code>.json` file placed next to `config.toml` (Docker:
`/config/lang/da.json`) is read when the page loads; it can also change a
few words of the English or French texts (`lang/en.json` with only those
texts). How to translate is explained in
[web/src/locales](https://github.com/Guiyomee/RustNVR/tree/main/web/src/locales).
Messages from the server (errors, log) and the names of the Home Assistant
entities stay in French.
Accounts are then managed in **Settings → Users**
([Accounts and security](EN-Accounts-and-security)).

## Updating

| Installation | Command |
|---|---|
| Docker | `docker compose pull && docker compose up -d` (Portainer: « Update the stack » with « Re-pull image ») |
| Proxmox | `pct exec <ctid> -- /usr/local/bin/rustnvr-update` |
| Debian / Ubuntu | `sudo rustnvr-update` |

The configuration, the settings and the recordings are kept; the database is
migrated at startup.

**Hearing of new versions**: nothing to set. RustNVR compares its version
with the latest release of the official repository, at startup then every
12 hours, and shows a banner with what is new and how to update. Nothing
installs by itself. About → Updates: a switch turns the check off. To watch
another repository (your Gitea, a fork):
`[updates] repository = "https://gitea.example.org/owner/RustNVR"` in
`config.toml`.

## Lost password

A new password for `admin` (created if it no longer exists, made
administrator, its sessions closed), drawn at random and shown; RustNVR can
keep running:

```sh
docker exec rustnvr rustnvr reset-password -c /config/config.toml                     # Docker
sudo runuser -u rustnvr -- rustnvr reset-password -c /etc/rustnvr/config.toml          # Debian / Ubuntu
pct exec <ctid> -- runuser -u rustnvr -- rustnvr reset-password -c /etc/rustnvr/config.toml  # Proxmox, from the host
```

`--user name` for another account, `--password-env VAR` to choose the
password (read from the variable `VAR`).
