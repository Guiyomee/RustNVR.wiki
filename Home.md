# RustNVR

<img src="https://raw.githubusercontent.com/Guiyomee/RustNVR/main/web/public/favicon.svg" width="72" height="72" alt="RustNVR">

**Français** · [English below](#english)

Enregistreur vidéo réseau (NVR) libre écrit en Rust, conçu pour consommer peu
de processeur et de mémoire : les flux H.264 / H.265 des caméras IP sont
reçus en RTSP et enregistrés **sans être décodés ni réencodés**.

![Vue d'ensemble](https://raw.githubusercontent.com/Guiyomee/RustNVR/main/docs/images/demo-overview.jpg)

Une [démo en ligne](https://guiyomee.github.io/RustNVR/) montre l'interface
avec des caméras fictives, sans rien installer.

| Guide | Pour |
|---|---|
| [Installation](FR-Installation) | choisir : [Docker](FR-Docker), [Proxmox (LXC)](FR-Proxmox) ou [Debian / Ubuntu](FR-Debian) ; premier accès, mises à jour |
| [Caméras](FR-Cameras) | ajouter une caméra, sous-flux, webcam USB, PTZ, republication RTSP |
| [Enregistrement et stockage](FR-Stockage) | continu ou sur mouvement, NAS, S3, SFTP, rétention, exports, sauvegarde |
| [Détection et IA](FR-Detection-et-IA) | zones, lignes de passage, reconnaissance d'objets |
| [Notifications](FR-Notifications) | Discord, ntfy, Telegram, webhooks (n8n, Node-RED…) |
| [Home Assistant](FR-Home-Assistant) | MQTT, entités, direct, interface dans la barre latérale, automatisations |
| [Comptes et sécurité](FR-Comptes-et-securite) | administrateurs, lecteurs, droits par caméra, HTTPS, proxy |
| [Dépannage](FR-Depannage) | caméra hors ligne, H.265, NAS, journaux, limites connues |

Ce wiki est le guide de RustNVR. La référence technique (API, topics MQTT,
mesures, développement) est dans le [dépôt](https://github.com/Guiyomee/RustNVR).

Une question, une caméra qui ne marche pas, une idée : venez en parler sur le
[Discord](https://discord.gg/6aDKTM6pXY) (salons « aide » et « idées »), ou ouvrez
une [issue](https://github.com/Guiyomee/RustNVR/issues), en français ou en
anglais.

---

## English

Open-source network video recorder (NVR) written in Rust, built to use little
CPU and memory: H.264 / H.265 streams from IP cameras are received over RTSP
and recorded **without decoding or re-encoding**.

An [online demo](https://guiyomee.github.io/RustNVR/) shows the interface with
fictional cameras, nothing to install.

| Guide | For |
|---|---|
| [Installation](EN-Installation) | choose: [Docker](EN-Docker), [Proxmox (LXC)](EN-Proxmox) or [Debian / Ubuntu](EN-Debian); first access, updates |
| [Cameras](EN-Cameras) | adding a camera, sub-stream, USB webcam, PTZ, RTSP republication |
| [Recording and storage](EN-Storage) | continuous or on motion, NAS, S3, SFTP, retention, exports, backup |
| [Detection and AI](EN-Detection-and-AI) | zones, crossing lines, object recognition |
| [Notifications](EN-Notifications) | Discord, ntfy, Telegram, webhooks (n8n, Node-RED…) |
| [Home Assistant](EN-Home-Assistant) | MQTT, entities, live view, interface in the side panel, automations |
| [Accounts and security](EN-Accounts-and-security) | administrators, viewers, rights per camera, HTTPS, proxy |
| [Troubleshooting](EN-Troubleshooting) | camera offline, H.265, NAS, logs, known limits |

This wiki is RustNVR's guide. The technical reference (API, MQTT topics,
measurements, development) is in the [repository](https://github.com/Guiyomee/RustNVR).

The interface itself is in English and French. A question, a camera that does
not work, an idea: come and talk about it on
[Discord](https://discord.gg/6aDKTM6pXY) (« aide » and « idées » channels,
English welcome), or open an [issue](https://github.com/Guiyomee/RustNVR/issues),
in English or French.
