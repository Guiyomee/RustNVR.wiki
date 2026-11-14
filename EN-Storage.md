# Recording and storage

[Français](FR-Stockage)

## How RustNVR records

- The camera's stream is written **as it is** into fragmented MP4, without
  decoding nor re-encoding, in segments of a chosen length, cut on a key
  frame.
- Each segment is first written as `.mp4.part`, flushed to disk, then
  renamed: a power cut leaves at worst one partial segment, repaired
  automatically at the next start.
- **The files are the reference**:
  `<folder>/<camera>/<YYYY-MM-DD>/<YYYYMMDDTHHMMSS.mmmZ>.mp4` (UTC time).
  They are ordinary MP4 files, readable without RustNVR (VLC, FFmpeg).

Per camera, **When to record**:

- **Continuously**: all the time;
- **Only on motion**: each event, with the seconds before (5 s by default,
  kept in memory) and after. Motion detection must be on for the camera
  (see [Detection and AI](EN-Detection-and-AI)).

Recording never depends on detection or AI: if they fail, videos go on.

## Storage destinations

**Settings → Storage** lists the storage destinations. Each camera records
to one or more of them (in its form); the « default » one is used for new
cameras.

| Kind | How |
|---|---|
| **Local disk** | the recordings folder |
| **Mounted folder / NAS share** | an SMB or NFS share mounted in the system (fstab), written directly |
| **S3** (Amazon, MinIO, Backblaze, Wasabi…) | finished segments uploaded one by one from a local waiting folder |
| **SFTP** | the same, to an SSH server; the server key is checked |

**NAS: tick « Network share must be mounted ».** RustNVR then checks that the
share is really mounted before writing: otherwise a missing NAS would let
RustNVR fill the empty folder on the system disk. While the NAS is down,
recording **falls back to the local disk**, then goes back to the NAS when it
returns. *(Since 2026.11.08)* The segment being written when the NAS fails
is not lost: its end goes on on the local disk, and its start, already on the
NAS, is recovered a few minutes after the NAS returns. The interface (bell), MQTT and the [notifications](EN-Notifications)
report a degraded storage.

With Docker, mount the share on the host, add it to `volumes` (for example
`/mnt/nas/rustnvr:/nas`), give the folder to account 1000
(`sudo chown -R 1000:1000 /mnt/nas/rustnvr`), then declare `/nas`. With
Proxmox, the `--smb` option of the install script does all that.

## Retention

Per storage destination and, if needed, per camera:

- **Keep (days)**: older videos are deleted;
- **Max size (GB)**: the oldest go beyond it;
- **Min free space (GB)**: room kept free on the disk.

Applied every 10 minutes. S3 and SFTP have no retention on the remote side:
use the bucket's lifecycle rules, or a clean-up on the server.

## Play back, export, protect

- **Playback**: a timeline per day, several cameras in sync, speeds ×1 to
  ×8, segments played one after the other without a pause.
- **Export**: one MP4 of the chosen period, copied as is or converted to
  H.264 for a player without H.265 (needs FFmpeg).
- **Protect**: the chosen period escapes the retention and the free-space
  reserve (31 days at most per protection), for example to keep the proof
  of an incident.
- **Bookmark** *(since 2026.11.08)*: a note on the moment being played
  (« parcel delivery »). It shows on the timeline and in the « Signets du
  jour » list (« Lire » button), on every device. It does not protect the
  video: combine it with « Protect » to keep it.

## Backing up the configuration

**Settings → Backup → Create a backup**: a `.rnvrbak` file encrypted with a
**passphrase**, with the cameras and their passwords, the storage, MQTT, AI,
webhooks, zones and lines. To restore (same page), RustNVR first shows a
preview, file by file; the restore takes effect at the next restart. Handy
before reinstalling or moving to another machine (Docker → LXC for
instance).

The videos are not in this backup: they are ordinary MP4 files, to copy as
such.
