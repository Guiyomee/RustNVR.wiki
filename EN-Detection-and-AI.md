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
- **Privacy masks**: rectangles (a neighbour's window, the street) ignored by
  detection and blacked out on the pictures (thumbnails, captures,
  notifications). The recorded video, never re-encoded, stays whole.

Each motion becomes an **event**: thumbnail, Events page, playback timeline,
MQTT and [notifications](EN-Notifications). An event ends a few seconds after
the motion stops.

*(Since 2026.11.08)* The Events page searches up to 30 days at once, by
recognized object and by zone (once a camera is chosen). On the timeline, an
event with a recognized object is marked in green and named; its thumbnail
shows on hover.

Shadows, foliage and rain can trigger it: lower the sensitivity, draw zones,
or add AI to keep only what matters.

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

## Object recognition (AI, optional)

Off by default, and no model is shipped. AI only analyses **the pictures of
detected motion** (5 at most per event), never the stream continuously: it
tells what moves (person, car, dog…).

**Settings → Artificial intelligence**, two providers:

| Provider | For |
|---|---|
| **Built-in** (YOLOX, run by RustNVR) | nothing else to install: **Download** button (YOLOX-nano, 3.7 MB, hash checked), then Save |
| **CodeProject.AI / DeepStack** | a separate server, mostly useful with an NVIDIA card |

Choosing a built-in model (one desktop processor core):

| Model | Time per picture | Result on real pictures |
|---|---|---|
| YOLOX-nano | ≈ 38 ms | people by day; misses people at night |
| YOLOX-s | ≈ 410 ms | every person, night included, no false alarm: the best trade-off |
| YOLOX-m | ≈ 830 ms | more confident, the largest reasonable without a graphics card |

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

**Keep the analysed pictures**, then **Replay the AI**: RustNVR keeps each
analysed picture with what it found there, and can replay a day with other
settings (« Before: nothing · Now: Person 78 % »). It is the right way to
pick a model or a threshold on your own pictures.

When the provider does not answer, the event is recorded anyway, without
objects. Details, measurements and graphics cards (in French):
[docs/AI.md](https://github.com/Guiyomee/RustNVR/blob/main/docs/AI.md).
