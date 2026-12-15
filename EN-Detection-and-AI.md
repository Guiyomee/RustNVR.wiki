# Detection and AI

[Français](FR-Detection-et-IA)

## Motion detection

Without AI: FFmpeg decodes the **sub-stream** into small grey pictures
(320 px, 5 pictures per second), compared with a slowly adapting background.
Measured cost: ≈ 2.4 % of one core per camera. FFmpeg is needed.

It is turned on camera by camera: the camera's page → **Detection** tab →
« Detect motion on this camera ».

- **Sensitivity**: from 1 (only large changes) to 100 (the slightest
  change). Changes of the overall lighting are ignored.
- **Detection zones**: polygons drawn on the picture, each with its own
  sensitivity. With zones, nothing counts outside them; without a zone, the
  whole picture counts. The zone's name comes with the event.
- **Privacy masks**: rectangles (a neighbour's window, the street) or,
  *since 2026.12.02*, polygons (« Polygone » button, then click the corners
  and « Terminer »; an orange point can be dragged to adjust a polygon,
  while drawing it or later, or a corner of a rectangle to resize it), ignored by detection and blacked out on the pictures
  (thumbnails, captures, notifications). A polygon is blacked out with thin
  horizontal bands that always cover it whole: along a slanted side, the
  black goes a little beyond it. The recorded video, never re-encoded, stays
  whole.

Each motion becomes an **event**: thumbnail, Events page, playback timeline,
MQTT and [notifications](EN-Notifications). An event ends a few seconds after
the motion stops.

*(Since 2026.11.08)* The Events page searches up to 30 days at once, by
recognized object and by zone (once a camera is chosen). On the timeline, an
event with a recognized object is marked in green and named; its thumbnail
shows on hover.

*(Since 2026.12.02)* An event in which the AI recognized something is
named after the object (Car, Person…) instead of Motion. The page keeps the camera, period and ticked types
from one visit to the next, in the same browser.

*(Since 2026.12.02)* **Deleting many events at once**: « Supprimer des
événements… » (Delete events…, administrator) opens a dialog with the page's
filters, which can be changed: camera, period (the last hours or days, or
"older than 7 / 30 days"), type, zone, recognized objects. It shows how many
events will go. With the AI, the type **"Motion without AI detection"**,
chosen by default, clears the noise (shadows, rain, leaves) while keeping
the people, vehicles or animals that came by; "Motion (with or without AI
detection)" takes everything. Two clicks on « Supprimer »; the pictures go too,
the videos and ongoing events stay (Videos page for the videos).

*(Since 2026.12.02)* **Choosing events one by one**: « Sélectionner »
(Select, administrator) puts a box on each event. A click ticks the event
instead of opening its video; a journey is ticked as a whole; "Select all
shown" takes those on screen. « Supprimer la sélection » (Delete the
selection) deletes the ticked events after a confirmation (1000 at most at
once); ongoing events cannot be ticked, the videos stay.

Shadows, foliage and rain can trigger it: lower the sensitivity, draw zones,
or add AI to keep only what matters.

**Frozen or covered picture** *(since 2026.11.10)*: while it runs, detection
also notices a picture that no longer changes at all for 5 minutes (a stuck
camera still sending its stream) or that turns uniform or blurred at once
for 1 minute (lens covered, a hand in front of the camera — recognized after
2026.11.10 —, light switched off). The camera then shows a
red badge, and the « Camera offline / back » [notifications](EN-Notifications)
report it, then its return. Night falling slowly and the infrared switching
on do not count. For a dark room whose light is switched off in the
evening, untick « Report a frozen or covered picture » in the camera's
Detection tab. Outside the ranges of its schedule, nothing is looked at.

**Fewer false motions at night** *(since 2026.12.01)*: in the camera's
Detection tab,
- **Ignore small specks (rain, snow, insects, leaves)**: only changes in
  one piece and large enough count. Drops, insects lit by the infrared or a
  pile of branches moving in the wind no longer trigger; a person or a car,
  even far away, is still detected.
- **Only when the AI recognizes an object** (with the AI): motion in which
  the AI sees nothing (a spider thread in front of the lens, an insect, a
  shadow) makes no notification, no event, nothing in Home Assistant.
  Recording still starts at once.
  *(Since 2026.12.02)* Below it, **Also delete the video of that motion**
  (camera recording on motion): once the motion is written, its video is
  deleted if the AI recognized nothing in it. Only the recordings with a
  person, a vehicle or an animal are left; a video shared with another
  event, or in a protected period, stays.

**Schedule** *(since 2026.11.08)*: in the Detection tab, ranges (days and
hours, for example « every day from 22:00 to 06:00 » or « Saturday and
Sunday, all day ») limit the camera's detection. Outside them, motion and
crossings do not count: no event, no notification, and a camera « on
motion » does not record. Continuous recording and manual events do not
change. Without a range, detection works all the time.

**Pausing all detection** (« at home » mode): the « Detection (all
cameras) » switch in Home Assistant (or MQTT). The interface then shows a
banner with a « Resume » button. The pause survives a restart; while paused,
cameras recording « on motion » record nothing.

## Crossing lines

Detection tab → **Crossing lines** (4 per camera): click two points on the
picture (gate, door, path). Each crossing is counted:

- **Direction**: both, the way of the arrow, or the other way;
- **Objects**: with AI, a crossing only counts when one of the ticked objects
  (for example « Person ») is seen at the line;
- **Count presence**: the arrow shows the way in; RustNVR counts who is
  inside (ins minus outs since midnight or the reset).

The counts show in the interface and in Home Assistant (MQTT), and a crossing
can trigger a notification.

## Journeys between cameras *(since 2026.11.10)*

When someone walks past several cameras (doorbell, then entrance, then
living room), RustNVR can group these events into one **journey**. It needs
the AI (below): only events where an object is recognized count.

**Settings → Journeys**: tell which camera may follow which other, one arrow
at a time. For example:

```
Doorbell → Garage
Doorbell → Entrance
Garage   → Entrance
Entrance → Living room
```

Any path that follows the arrows is recognized, whole or in part (Doorbell →
Entrance → Living room, or Garage → Entrance). For each arrow:

- **Max delay** (30 s by default): the longest time between the end of the
  event on the first camera and the start of the one on the next. Allow
  plenty if one may stop on the way (putting the shopping down).
- **Also the other way** (ticked by default): for someone leaving.

*(Since 2026.12.01)* A camera **in the middle** of the journey need not
recognize the person: plain motion on it, within the delays of its arrows,
joins the two cameras where the person was seen (Doorbell → Garage → Garden,
even when the AI sees nobody from behind on the garage). If several motions
could, RustNVR takes none.

A journey only links the same kind of object (a person then a person). When
two people walk by at once and RustNVR cannot tell who is who, it links
nothing rather than getting it wrong. The cameras are put in the order they
saw motion, even when the AI recognizes the person later on one of them.

In **Events**, a journey is one card with the pictures one after the other
and the path (« Doorbell → Entrance → Living room »); a click opens it in
**Playback**, its cameras side by side, at the moment it starts. The
interface shows a notification when the journey is over. The card's
**Export** button makes one MP4 of the journey: the cameras one after the
other, with a « camera · time » banner and their sound (to keep it or send
it).

## Object recognition (AI, optional)

Off by default, and no model is shipped. AI only analyses **the pictures of
detected motion** (5 at the start of each event), never the stream
continuously: it tells what moves (person, car, dog…).

*(Since 2026.11.10)* **During a long motion**, the AI keeps looking: one
picture every 30 s while the motion lasts (your choice: 30 s, 1 min or not
at all). Rain in infrared light, wind in the trees or headlights can make a
motion last for minutes; without this, someone passing meanwhile would not
be recognized. Cost with the built-in model: ≈ 4 % of one core per camera
concerned, only during such motion.

**Settings → Artificial intelligence**, two providers:

| Provider | For |
|---|---|
| **Built-in** (YOLOX, run by RustNVR) | nothing else to install: **Download** button (YOLOX-nano, 3.7 MB, hash checked), then Save |
| **CodeProject.AI / DeepStack** | a separate server, mostly useful with an NVIDIA card; not updated since December 2024 (DeepStack since 2022) |

Choosing a built-in model (one desktop processor core):

| Model | Time per picture | Result on real pictures |
|---|---|---|
| YOLOX-nano | ≈ 38 ms | people by day; misses people at night |
| YOLOX-s | ≈ 410 ms | every person, night included, no false alarm: the best trade-off |
| YOLOX-m | ≈ 830 ms | more confident, the largest reasonable without a graphics card |

*(Since 2026.11.10)* Installed from the archive (Debian, Proxmox), RustNVR
computes with **ONNX Runtime**, shipped with it: **2 to 4 times faster** than
the times above, with the same results (YOLOX-m ≈ 0.3 s on an i5-6500,
YOLOX-s ≈ 1.7 s on a Raspberry Pi 4). Settings → Artificial intelligence
shows "Computing: CPU · ONNX Runtime". The Docker image keeps the former
engine for now ("CPU · tract"); *(since 2026.12.02)* Settings → Artificial
intelligence then says so with a warning and what to do. ONNX Runtime spreads each picture over all
the cores of the container or LXC: the more it has, the faster (YOLOX-m:
0.8 s with 2 cores, 0.3 s with 4). To leave one free,
on a Raspberry Pi for instance, add `RUSTNVR_AI_THREADS=3` to
`/etc/rustnvr/rustnvr.env` and restart RustNVR.

### On the Intel graphics chip *(since 2026.11.12)*

On an **Intel processor of 6th generation or later** (mini-PC, NUC, i3/i5/i7
with integrated graphics, N100, Core Ultra), the built-in AI can compute on
the **graphics chip** with OpenVINO, Intel's engine: about **twice as
fast**, and the processor stays free for the rest (YOLOX-m: 180 ms instead
of 446 ms on an HD 530 chip).

1. Give the chip to RustNVR, as for video conversion:
   - **Docker**: `devices: ["/dev/dri:/dev/dri"]` and `group_add` with the
     host's `render` group (`getent group render`);
   - **Proxmox LXC**: `pct set <id> -dev0 /dev/dri/renderD128,gid=<gid of
     the render group in the LXC>`, then restart the LXC (the Proxmox script
     does it with the "graphics chip" option).
     If the chip comes **after** RustNVR was installed, its service does not
     see it yet (`PrivateDevices` hardening): run the RustNVR update, which
     sets it, or add the file
     `/etc/systemd/system/rustnvr.service.d/devices.conf` holding
     `[Service]` then `PrivateDevices=no`, then `systemctl daemon-reload &&
     systemctl restart rustnvr`.
2. **Settings → Artificial intelligence → Computing**: **Download** button.
   It fetches OpenVINO (85 MB) and, when the machine has none, **Intel's
   compute driver** (110 to 150 MB depending on the chip), kept in the data
   folder: nothing is installed in the system, it also works on Debian 13
   and in Docker.
3. Keep **Automatic** (the default), then **restart RustNVR**. "Computing"
   then shows "GPU Intel · OpenVINO". "Processor only" leaves the chip to the
   video conversions. When a new version of RustNVR brings a newer OpenVINO
   or driver, the button becomes **Update**.

If the chip is lost on the way (given to a VM, driver crash), recognition
moves to the processor by itself after 3 failures, then tries the chip
again every 10 minutes and goes back to it as soon as it answers: nothing
to restart.

The first start on the chip takes a few more seconds (the chip prepares the
model, once and for all); RustNVR's memory grows by about 350 MiB (Intel's
driver). If the chip does not answer, RustNVR computes on the processor and
the setting says what is missing (chip not visible, access denied, chip too
old). On **Debian 12** with a chip of 12th generation or later, install
Debian's driver instead (`apt install intel-opencl-icd`): RustNVR then uses
it without downloading anything.

For an **NVIDIA** card, go through CodeProject.AI (above); it has not been
updated since December 2024, but stays supported.

### On an NVIDIA card *(since 2026.12.01, being tested)*

With a recent **NVIDIA** card (Turing generation or later: GTX 16xx, RTX
20xx and newer) and its driver **580 or later** on the machine, the
built-in AI can compute on the card with **CUDA**. ⚠ Not yet tried on a
real card: your feedback is welcome.

1. Give the card to RustNVR:
   - **Docker**: the NVIDIA Container Toolkit on the host, then
     `gpus: all` in `compose.yaml` (lines ready as comments);
   - **Proxmox LXC**: the driver on the host, the same version in the LXC
     without its kernel module (`./NVIDIA-Linux-x86_64-<version>.run
     --no-kernel-modules`) and the `/dev/nvidia*` devices passed
     (`lxc.cgroup2.devices.allow` and `lxc.mount.entry` lines, see
     docs/AI.md);
   - **Debian**: the `nvidia-driver` package; `nvidia-smi` must see the
     card.
2. **Settings → Artificial intelligence → Computing**: the **NVIDIA card**
   block says whether the card is ready, then **Download CUDA** (≈ 1.5 GB,
   official packages of Microsoft and NVIDIA, kept in the data folder).
3. Keep **Automatic**, then **restart RustNVR**: "Computing" shows "GPU
   NVIDIA". In automatic, the NVIDIA card goes before the Intel chip.

If the card is not ready, RustNVR computes on the Intel chip or the
processor, and the setting says what is missing.

### On a Google Coral *(since 2026.11.12)*

A **Google Coral** (USB Accelerator, or M.2 / Mini PCIe card) analyses a
picture in about ten milliseconds, and the processor stays free. RustNVR uses
it directly, as Frigate does, without CodeProject.AI or Python. Contributed by
cddu33, tried on a real USB Coral.

1. Give the Coral to RustNVR:
   - **Proxmox LXC**: `rustnvr-lxc.sh --coral` (udev rule on the host, USB
     bus or `/dev/apex_0` passed through);
   - **Docker**: `devices: ["/dev/bus/usb:/dev/bus/usb"]` (or `/dev/apex_0`
     for a PCIe Coral), with the udev rule of
     `packaging/udev/60-rustnvr-coral.rules` on the host;
   - **Debian**: `install.sh` sets the udev rule and installs libusb.

   *(Since 2026.12.02)* On Debian and Proxmox, the installation and the
   updates also give the service access to the devices
   (`PrivateDevices=no`) when a Coral is there. Before, without a graphics
   card, the Coral stayed « access denied »: the update to that version
   followed by a second `rustnvr-update` fixes it.
2. **Settings → Artificial intelligence → Google Coral (Edge TPU)**: the box
   shows the libraries and the Corals seen. **Download** the SSDLite
   MobileDet model (5.4 MB), then Save.
3. "Computing" shows "Coral USB · Edge TPU".

An unplugged Coral is opened again by itself once plugged back. It serves
one program at a time: stop Frigate if it uses it too. From an earlier
version installed from the archive, run `rustnvr-update` **twice** (the first
time, the old update script runs).

Useful settings:

- **Minimum confidence**: 0.5 is a good start for the built-in model; a
  **stricter threshold at night** avoids insects and rain in infrared. The
  night can follow fixed hours, or *(since 2026.11.08)* **each camera's night
  vision**: the night threshold applies as soon as it switches to black and
  white, a dark day or a garage included.
- **Objects to recognize**: globally, then per camera (Detection tab).
- **Objects per zone**: a person only counts when their feet are in a zone
  where « Person » is ticked; someone on the pavement is ignored.
- **Analyse**: shows what AI sees on a capture of a camera.

**Full-resolution photo from the camera** *(since 2026.11.10)*: by default,
an event's picture comes from the sub stream (often 640 px wide). In the
Detection tab of a camera whose ONVIF port is set, the « Full-resolution
photo from the camera (ONVIF) » box asks the camera itself for it, in full
definition (masks applied): thumbnail, AI, notifications and kept
pictures are sharper. **Size**: 1280 px (light), 1920 px (advised) or the
camera's own size, heavier but handy to zoom on a face or a plate; AI gains
nothing, it analyses at 640 px. The **Try** button shows the
photo, its size and how long the camera takes to give it: decide camera by
camera. Not every camera gives its full definition through ONVIF: an EZVIZ
H8c, for instance, only gives 768×432 for a 1920×1080 stream; the option
then brings nothing. A Reolink PoE doorbell gives 1920×1440, but Reolink
cameras serve the photo on their **HTTP port**, off by default: turn it on
in the Reolink app (Network → Advanced → Port settings → HTTP). When the camera does not give it within 3 s, or refuses, the event
takes the usual picture and the log says why.

*(Since 2026.12.02)* **Look closer at small motion** (on by default):
the model shrinks the picture before analysing it, and a cat at the far end
of the garden is then a dozen pixels. When what moves is small and nothing
the AI recognized covers it (a car parked elsewhere does not count), RustNVR cuts a square around the
motion out of the main stream, in full definition, and has it analysed
too; what is found there is placed on the whole picture, with its box. It
costs one more analysis, in that case only. A large motion (someone close
to the camera) is not concerned. The zoom only looks where the detection
sees motion: an animal sitting and barely moving does not trigger the
detection; for an animal far from the camera, a high sensitivity or a zone
drawn where it passes helps.

**Keep the analysed pictures**, then **Replay the AI**: RustNVR keeps each
analysed picture with what it found there, and can replay a day with other
settings (« Before: nothing · Now: Person 78 % »). It is the right way to
pick a model or a threshold on your own pictures. One picture is deleted
from the **Pictures** page *(since 2026.11.11)*, a whole day from « Replay
the AI ».
*(Since 2026.12.02)* **Many pictures at once**: on the Pictures page,
« Supprimer des images… » (Delete pictures…, administrator) opens a dialog
with the camera, the period (including "older than 7 / 30 days"), the type
and the objects, and shows how many pictures will go and the space they
free. The type **"Without AI detection"**, chosen by default, erases the
pictures where the AI kept nothing (shadows, rain, leaves); "With a
recognized object" and "All" take the rest. Two clicks on « Supprimer »;
the events and the videos stay.
*(Since 2026.12.01)* With **Read license plates**, the replay also reads
the plate of the vehicles (« Car 64 % (AB123CD) »). It reads it on the kept
picture, the sub stream's, smaller: it reads fewer than live.
*(Since 2026.12.01)* The replay applies the confidence threshold of
the picture itself: day or night by its time, and by the camera's night
vision at that moment if your night threshold follows it.

### Read license plates *(since 2026.11.11)*

Settings → **Artificial intelligence** → tick **Read license plates**, then
download the two small models offered (13 MB in all, MIT licence) and
save. It works with the built-in AI as with CodeProject.AI.

When a car, truck, bus or motorcycle is recognized, RustNVR takes a picture
of the **main stream** and reads the plate. It shows in the event (« Car
92 % · AB-123-CD »), goes to MQTT and the notifications (variable
`{plaque}`), and can be searched in **Events** → **Plate** (a part is
enough: `AB-12`).

The plate must be at least **60 pixels wide** in the picture: a camera
filming the entrance or the driveway close enough. A plate is kept only when
every character is read with high confidence: better nothing than a wrong
plate. Plates stay on your server, and go away with the events.

**Known plates**: under « Read license plates », « Add a plate » links a
plate to a name (« Paul's car »). When it is read, the name shows with it:
« AB-123-CD (Paul) » in the event, in the notifications (`{plaque}`) and in
MQTT (`plate_owner`).

When the provider does not answer, the event is recorded anyway, without
objects. Details, measurements and graphics cards (in French):
[docs/AI.md](https://github.com/Guiyomee/RustNVR/blob/main/docs/AI.md).

## AI assistant (MCP) *(since 2026.12.02)*

Unrelated to object recognition: the **MCP server** lets an AI assistant
(Claude Desktop, Claude Code, Home Assistant, n8n…) look at RustNVR and,
depending on the level chosen, drive it. Off by default; it needs accounts
(Settings → Users).

**Turn it on**: Settings → Artificial intelligence → **MCP** tab, « MCP
server » switch, then the **highest level**:

- **Read**: cameras, events, recordings, storage, pictures; the assistant
  changes nothing;
- **Act**: also pause detection or a camera, PTZ positions, bookmarks,
  protecting a period, exporting a clip, time-lapse, manual event;
- **Administer**: also logs, detection and AI settings, restarting a camera,
  deleting events (always with a preview first).

Each tool can also be unticked one by one. An assistant never gets more than
the account of its token: a viewer, or a read-only token, only reads, and
only its cameras. Accounts, passwords, tokens, backups, updates, adding or
removing cameras and storage are **never** offered. Actions go to the
activity log and are listed under « Latest actions ».

**Connect an assistant**: create an [API token](EN-Accounts-and-security)
(read-only advised). The MCP tab gives the address and ready-to-copy
commands, for instance for Claude Code:

```sh
claude mcp add --transport http rustnvr https://nvr.local:8080/api/v1/mcp \
  --header "Authorization: Bearer rnvr_…"
```

Claude Desktop goes through the `rustnvr mcp` command, which relays to the
server; the token is read from an environment variable:

```json
{ "mcpServers": { "rustnvr": {
    "command": "rustnvr",
    "args": ["mcp", "--url", "https://nvr.local:8080"],
    "env": { "RUSTNVR_TOKEN": "rnvr_…" } } } }
```

Meant for the local network or a VPN: never open it to the Internet (no
claude.ai remote connector). Pictures sent to the assistant are scaled down
to « Picture size » (1280 px by default); videos never go through it, an
export gives a download link.
