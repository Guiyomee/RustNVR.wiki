# Home Assistant

[English](EN-Home-Assistant)

RustNVR s'intègre à Home Assistant par **MQTT avec découverte automatique** :
aucune intégration à installer, les entités apparaissent d'elles-mêmes.
Vérifié avec une installation Home Assistant réelle. Les exemples
d'automatisations ci-dessous utilisent ces entités ; vérifiez les
identifiants exacts dans **Paramètres → Appareils et services → Entités**.

## 1. Connecter RustNVR

1. Dans Home Assistant : installez le module complémentaire **Mosquitto
   broker** et l'intégration **MQTT** ; créez un utilisateur Home Assistant
   dédié (par exemple `rustnvr`), que le broker accepte.
2. Dans RustNVR : **Paramètres → MQTT / Home Assistant**, cochez « Se
   connecter », saisissez l'adresse de Home Assistant, le port `1883` (ou
   `8883` avec TLS), l'utilisateur et le mot de passe, puis **Enregistrer et
   se connecter**. L'état passe à « Connecté ».
3. Dans Home Assistant : **Paramètres → Appareils et services → MQTT** : un
   appareil « RustNVR » et un appareil par caméra.

Topics, TLS, comportement en cas de panne :
[docs/MQTT.md](https://github.com/Guiyomee/RustNVR/blob/main/docs/MQTT.md).

## 2. Entités

Pour une caméra nommée « Jardin » :

| Entité | Identifiant | Usage |
|---|---|---|
| Mouvement | `binary_sensor.jardin_mouvement` | déclencheur d'automatisations |
| Connexion | `binary_sensor.jardin_connexion` | caméra hors ligne |
| Enregistrement continu | `binary_sensor.jardin_enregistrement_continu` | état |
| Détection de mouvement | `switch.jardin_detection_de_mouvement` | activer / couper la détection |
| Enregistrement du son | `switch.jardin_enregistrement_du_son` | enregistrer ou non le son |
| Vision nocturne | `binary_sensor.jardin_vision_nocturne` | la caméra filme en infrarouge (image en noir et blanc) *(depuis la 2026.11.07)* |
| Redémarrer la caméra | `button.jardin_redemarrer_la_camera` | caméras avec un port ONVIF *(depuis la 2026.11.07)* |
| Caméra active | `switch.jardin_camera_active` | coupé : caméra en pause (ni connexion, ni enregistrement) jusqu'à ce qu'on le rallume ou au redémarrage de RustNVR *(depuis la 2026.11.07)* |
| Notifications | `switch.jardin_notifications` | coupé : plus de notification (webhooks) de ses mouvements, objets et passages ; elle enregistre toujours, les pannes passent toujours (voir [Notifications](FR-Notifications)) *(depuis la 2026.11.09)* |
| Personne | `binary_sensor.jardin_personne` (avec l'IA) | personne reconnue pendant le mouvement |
| Véhicule *(depuis la 2026.12.02)* | `binary_sensor.jardin_vehicule` (avec l'IA) | voiture, camion, bus, moto, vélo… reconnu pendant le mouvement |
| Animal *(depuis la 2026.12.02)* | `binary_sensor.jardin_animal` (avec l'IA) | chien, chat, oiseau… reconnu pendant le mouvement |
| Clip en cours *(depuis la 2026.12.02)* | `binary_sensor.jardin_clip_en_cours` (avec les clips) | le clip vidéo d'un événement terminé est en préparation |
| Dernier clip *(depuis la 2026.12.02)* | `sensor.jardin_dernier_clip` (avec les clips) | heure de fin de l'événement du dernier clip (« il y a 12 minutes ») ; attributs `clip_url` (adresse du MP4), `id`, `start_ms`, `end_ms`, `objects`, `bytes` |
| Dernier time-lapse *(depuis la 2026.12.02)* | `sensor.jardin_dernier_time_lapse` | période de la dernière vidéo de time-lapse prête (quotidien, au choix ou à la demande) ; attributs `rule`, `rule_name`, `path`, `url`, `bytes` |
| Personnes *(depuis la 2026.12.01)* | `sensor.jardin_personnes` (avec l'IA) | nombre de personnes vues pendant le mouvement en cours, 0 à sa fin |
| Dernier mouvement | `camera.jardin_dernier_mouvement` | image du début du dernier événement |
| Dernière personne | `camera.jardin_derniere_personne` (avec l'IA) | image de la personne reconnue, avec son cadre |
| Mode d'enregistrement | `select.jardin_mode_d_enregistrement` | « Continu », « Sur mouvement », « Arrêté » |
| Créer un événement | `button.jardin_creer_un_evenement` | événement manuel de 30 s (sonnette, alarme…) |
| Prendre une capture | `button.jardin_prendre_une_capture` | image tout de suite, sur l'entité « Capture » |
| Capture | `camera.jardin_capture` | dernière image prise par le bouton |
| Position PTZ | `select.jardin_position_ptz` | caméras motorisées : aller à une position enregistrée |
| PTZ gauche, droite, haut, bas, zoom avant, zoom arrière | `button.jardin_ptz_gauche`… | caméras motorisées : chaque appui fait bouger la caméra un court instant *(depuis la 2026.11.08)* |
| Présents · ligne | `sensor.…` et un bouton de remise à zéro | lignes qui comptent les présences |

Appareil « RustNVR » : `sensor.rustnvr_cameras_en_ligne`,
`sensor.rustnvr_disque_des_enregistrements` (% utilisé), « Espace disque
faible » et « Stockage dégradé » (`binary_sensor`, classe « problème »), et
`switch.rustnvr_detection_toutes_les_cameras` : détection en marche ou en
pause sur toutes les caméras.

Certains identifiants suivent la règle de nommage de Home Assistant sans
avoir été relevés sur une vraie installation : vérifiez-les dans la liste
des entités. Toutes passent à « indisponible » quand RustNVR s'arrête.

## 3. Le direct dans Home Assistant

L'entité `camera` de MQTT est l'image fixe du dernier mouvement. Pour la
vidéo en direct, activez la [republication RTSP](FR-Cameras#republication-rtsp),
puis ajoutez l'intégration **Generic Camera** avec l'adresse affichée dans
l'onglet Configuration de la caméra :

```
rtsp://<machine-rustnvr>:8554/jardin/sub     (sous-flux, plus léger)
rtsp://<machine-rustnvr>:8554/jardin         (flux principal)
```

Transport **TCP** ; identifiant et mot de passe de la republication, ou ceux
de la caméra si elle a les siens. Home Assistant lit le flux que RustNVR
reçoit déjà : la caméra ne voit toujours qu'une connexion, et rien n'est
converti (une caméra H.265 reste en H.265). Si Home Assistant tourne sur une
autre machine, l'adresse d'écoute doit être `0.0.0.0:8554`, avec un mot de
passe ; ne l'exposez pas sur Internet.

Exemple de tableau de bord :

```yaml
type: vertical-stack
cards:
  - type: picture-entity
    entity: camera.jardin_dernier_mouvement
    name: Jardin — dernier mouvement
    camera_view: auto
  - type: entities
    entities:
      - binary_sensor.jardin_mouvement
      - binary_sensor.jardin_connexion
      - switch.jardin_detection_de_mouvement
      - sensor.rustnvr_cameras_en_ligne
      - sensor.rustnvr_disque_des_enregistrements
```

## 4. L'interface dans la barre latérale *(depuis la 2026.11.08)*

Toute l'interface de RustNVR (direct, relecture, événements, réglages) peut
s'ouvrir dans la barre latérale de Home Assistant, comme Frigate avec
« Frigate Proxy ». C'est l'app **RustNVR Proxy**, fournie dans le dépôt de
RustNVR, pour Home Assistant OS ou Supervised. RustNVR continue de tourner où
il est (Docker, Proxmox, Debian) : l'app ne fait que relayer. Pas de port à
ouvrir en plus : on passe par Home Assistant, y compris depuis son appli
mobile et à distance.

1. **Paramètres → Apps → Magasin d'apps → ⋮ → Dépôts** : ajoutez
   `https://github.com/Guiyomee/RustNVR-HomeAssistant` *(depuis la
   2026.11.11 ; avant : `https://github.com/Guiyomee/RustNVR`)*.
   **Déjà installée depuis l'ancien dépôt** : ajoutez le nouveau, installez
   « RustNVR Proxy » depuis lui avec les mêmes options, puis désinstallez
   l'ancienne et retirez l'ancien dépôt.
2. Installez **RustNVR Proxy**. Dans **Configuration**, réglez `server` sur
   l'adresse de RustNVR vue depuis Home Assistant, sans chemin, par exemple
   `http://192.168.1.10:8080` (ou `https://…` si RustNVR sert lui-même le
   HTTPS).
   *Depuis l'app 1.1.0*, deux options de plus :
   - `page` : la page ouverte par le panneau, `overview` (vue d'ensemble,
     par défaut), `wall` (mur d'écrans), `events`, `images` ou `playback`.
     Elle vaut pour tous les appareils ; laissée sur `overview`, chaque
     navigateur suit sa propre page d'accueil (Paramètres → Général, depuis
     la 2026.11.09) ;
   - `users` (facultatif) : les comptes Home Assistant qui peuvent ouvrir
     le panneau, administrateurs compris (voir ci-dessous).
3. Démarrez l'app et cochez **« Afficher dans la barre latérale »**. Le
   panneau **RustNVR** ouvre l'interface ; si des comptes sont configurés,
   connectez-vous une fois (la session est gardée).

**Qui voit le panneau** *(depuis l'app 1.1.0)* : tous les
comptes Home Assistant, administrateurs ou non. Ce que chacun peut faire
dépend de son compte RustNVR : donnez un compte **lecteur** à ceux qui
doivent seulement regarder (voir [Comptes et sécurité](FR-Comptes-et-securite)).

- Sans `users`, l'app n'ouvre l'interface que si RustNVR demande une
  connexion. S'il n'a aucun compte, le panneau affiche une page qui
  l'explique, sinon tout compte Home Assistant pourrait tout y modifier :
  créez d'abord un compte administrateur en ouvrant RustNVR à son adresse.
- Avec `users`, seuls ces comptes passent (le nom d'utilisateur, pas le nom
  affiché), même si RustNVR n'a pas de comptes. Un compte refusé voit son
  nom d'utilisateur sur la page de refus : recopiez-le dans `users`.

Si des comptes sont configurés, déclarez Home Assistant comme proxy de
confiance : les échecs de connexion bloquent alors la personne qui se trompe,
et non Home Assistant tout entier (voir
[Comptes et sécurité](FR-Comptes-et-securite)).

```toml
[web]
trusted_proxies = ["192.168.1.5", "172.30.32.0/23"]   # IP de Home Assistant, réseau interne de ses apps
```

**Dépannage**

- **Page blanche ou « 502 »** : RustNVR est injoignable depuis Home
  Assistant ; vérifiez `server` (journal de l'app).
- **« … ne permettra pas d'afficher la page si celle-ci est intégrée par un
  autre site »** (ou « refused to connect ») : RustNVR sert lui-même le HTTPS
  et `server` commence par `http://`. Il renvoie alors le navigateur vers
  son adresse directe, qui refuse d'être affichée dans un cadre. Mettez
  `server` en `https://…` et redémarrez l'app.
- **L'interface s'affiche mais pas la vidéo** : le direct passe par un
  WebSocket ; un reverse proxy placé devant Home Assistant doit les laisser
  passer (c'est déjà nécessaire pour Home Assistant lui-même).
- **Retour à la page de connexion sans message** : le navigateur refuse le
  cookie de session. Un cookie `rustnvr_session` laissé par un accès direct
  en HTTPS à la même adresse peut gêner : effacez les cookies du site de Home
  Assistant.
- **« cross-origin request refused »** : un reverse proxy devant Home
  Assistant doit transmettre l'en-tête `Host` d'origine (ou
  `X-Forwarded-Host`).

### RustNVR dans Home Assistant : l'app « RustNVR » *(BETA, depuis la 2026.11.11)*

Sans autre machine : l'app **RustNVR** fait tourner RustNVR lui-même dans
Home Assistant OS (mini-PC, NUC, VM en x86-64, ou Raspberry Pi 4 et 5). C'est
sa première version publique : elle est marquée « expérimentale » dans le
magasin d'apps, dites-nous ce qui ne va pas.

1. Même dépôt que ci-dessus (`https://github.com/Guiyomee/RustNVR-HomeAssistant`), puis
   installez **RustNVR** (pas « RustNVR Proxy »).
2. **Configuration** : le mot de passe du compte `admin` de RustNVR
   (8 caractères au moins).
3. Démarrez l'app, cochez **« Afficher dans la barre latérale »**, ouvrez le
   panneau, connectez-vous avec `admin` et ajoutez vos caméras.

Les enregistrements vont dans `/media/rustnvr` (dossier « Médias », hors des
sauvegardes de Home Assistant) ; un NAS ajouté dans Home Assistant
(Paramètres → Système → Stockage → Stockage réseau, usage « Médias ») se
choisit ensuite dans Paramètres → Stockage de RustNVR. MQTT se règle dans
l'onglet **Configuration** de l'app : sans adresse de broker, le Mosquitto
de Home Assistant est branché tout seul ; l'app s'y présente comme
`rustnvr-ha`, pour ne pas gêner un autre RustNVR branché dessus. Le port 8080
(onglet Réseau de l'app, fermé par défaut) ouvre l'interface hors de Home
Assistant, en HTTP. La découverte ONVIF (multicast) ne passe pas depuis
l'app : donnez l'adresse des caméras à la main si besoin.

**Republication RTSP depuis l'app** (VLC, Frigate, Generic Camera) :
- dans RustNVR (Paramètres → Réseau), l'adresse d'écoute est
  `0.0.0.0:8554` : l'adresse IP de Home Assistant n'existe pas dans l'app
  (« Cannot assign requested address ») ;
- le port s'ouvre ensuite dans l'onglet **Configuration → Réseau** de
  l'app. Son champ est caché : menu ⋮ de la carte Réseau → **« Afficher
  les ports désactivés »**. Tant qu'il est vide, le port 8554 de la machine
  Home Assistant ne mène pas à RustNVR, même si RustNVR affiche « Active » ;
- chaque port de l'onglet Réseau a son propre numéro. Si une autre app
  utilise déjà le 8554 (Frigate, par exemple), Home Assistant refuse de
  démarrer RustNVR (« port 8554 is already in use ») : un autre numéro
  libre (8555…) convient, et c'est lui qui va dans l'adresse
  (`rtsp://<home-assistant>:8555/<identifiant technique>`), alors que
  RustNVR affiche toujours le port 8554 de l'app.

## 5. Automatisations

Remplacez `mobile_app_mon_telephone` par votre appareil.

**Notification avec l'image du mouvement.** Le délai laisse à RustNVR le
temps de publier l'image (prise moins d'une seconde après le début) :

```yaml
alias: Mouvement au jardin
triggers:
  - trigger: state
    entity_id: binary_sensor.jardin_mouvement
    to: "on"
actions:
  - delay: "00:00:02"
  - action: notify.mobile_app_mon_telephone
    data:
      title: Mouvement — Jardin
      message: "{{ now().strftime('%H:%M:%S') }}"
      data:
        image: /api/camera_proxy/camera.jardin_dernier_mouvement
mode: single
```

**Notification quand une personne est reconnue** (IA, voir
[Détection et IA](FR-Detection-et-IA)) : l'image est celle où la personne a
été reconnue, avec son cadre, publiée avant que le capteur passe à « on ».

```yaml
alias: Personne au jardin
triggers:
  - trigger: state
    entity_id: binary_sensor.jardin_personne
    to: "on"
actions:
  - action: notify.mobile_app_mon_telephone
    data:
      title: Personne détectée — Jardin
      message: "{{ now().strftime('%H:%M:%S') }}"
      data:
        image: /api/camera_proxy/camera.jardin_derniere_personne
mode: single
```

**Recevoir la vidéo de l'événement** *(depuis la 2026.12.02)* : dans
RustNVR, Paramètres → MQTT → « Clips des événements », cocher « Faire un clip
vidéo de chaque événement terminé » et donner l'adresse de RustNVR vue par
Home Assistant (par exemple `http://192.168.1.20:8080`). À la fin de chaque
événement, une fois son enregistrement écrit (jusqu'à une minute plus tard),
RustNVR découpe un MP4 (quelques secondes avant et après, masques de
confidentialité compris) et met à jour « Dernier clip » : son état est l'heure
de l'événement, l'adresse du MP4 est dans son attribut `clip_url`. Les
réglages choisissent les secondes avant et après, la durée et la taille
maximales, la définition et le nombre de jours de conservation (7 par
défaut). L'adresse s'ouvre sans compte : elle est impossible à deviner, mais
quiconque la reçoit peut voir le clip jusqu'à sa suppression.

```yaml
alias: Vidéo du jardin
triggers:
  - trigger: state
    entity_id: sensor.jardin_dernier_clip
actions:
  - action: notify.mobile_app_mon_telephone
    data:
      title: Mouvement — Jardin
      message: "{{ state_attr('sensor.jardin_dernier_clip', 'objects') | join(', ') }}"
      data:
        video: "{{ state_attr('sensor.jardin_dernier_clip', 'clip_url') }}"
mode: queued
```

Le téléphone doit pouvoir joindre l'adresse de RustNVR (même réseau, ou
VPN). Les webhooks JSON reçoivent la même adresse en cochant « Clip prêt »
(voir [Notifications](FR-Notifications)).

**Recevoir les time-lapses** *(depuis la 2026.12.02)* : chaque vidéo
prête d'un time-lapse (le quotidien, avec `rule_name` « Quotidien », ou un
time-lapse au choix, voir [Stockage](FR-Stockage)) est publiée
sur `rustnvr/<caméra>/timelapse` (gardé) : `rule_name`, `video` (la
période, par exemple `2026-W50`), `path` (adresse dans RustNVR, avec
compte), `url` (lien sans compte, seulement avec les clips des événements
cochés) et `bytes`.

```yaml
alias: Time-lapse du jardin
triggers:
  - trigger: mqtt
    topic: rustnvr/jardin/timelapse
actions:
  - action: notify.mobile_app_mon_telephone
    data:
      title: "Time-lapse {{ trigger.payload_json.rule_name }}"
      message: "{{ trigger.payload_json.video }}"
      data:
        video: "{{ trigger.payload_json.url }}"
mode: queued
```

**Mettre toute la détection en pause** quand quelqu'un est à la maison, la
reprendre au départ, sans toucher aux réglages des caméras :

```yaml
alias: RustNVR selon présence
triggers:
  - trigger: state
    entity_id: zone.home
actions:
  - action: >-
      {{ 'switch.turn_off' if states('zone.home') | int(0) > 0 else 'switch.turn_on' }}
    target:
      entity_id: switch.rustnvr_detection_toutes_les_cameras
```

Pour une seule caméra, la même chose sur
`switch.jardin_detection_de_mouvement`. Pour **couper complètement une
caméra d'intérieur** quand quelqu'un est là (ni connexion, ni
enregistrement), la même automatisation sur `switch.salon_camera_active` :
RustNVR la reprend au départ, ou à son prochain redémarrage.

**Sonnette** : créer un événement et prendre une image quand on sonne
(`binary_sensor.sonnette` est à remplacer par votre sonnette) :

```yaml
alias: Sonnette
triggers:
  - trigger: state
    entity_id: binary_sensor.sonnette
    to: "on"
actions:
  - action: button.press
    target:
      entity_id:
        - button.entree_creer_un_evenement
        - button.entree_prendre_une_capture
  - delay: "00:00:03"
  - action: notify.mobile_app_mon_telephone
    data:
      title: On sonne
      message: "{{ now().strftime('%H:%M:%S') }}"
      data:
        image: /api/camera_proxy/camera.entree_capture
mode: single
```

Un événement d'une autre durée : `mqtt.publish` sur
`rustnvr/entree/event/create` avec `payload: "120"` (secondes).

*(Depuis la 2026.12.02)* **Un événement qui dure tant qu'un capteur est
allumé** : `payload: "ON"` ouvre l'événement (une caméra « Sur mouvement »
enregistre), `payload: "OFF"` le termine ; sans `OFF`, il se termine seul
au bout d'une heure. Pratique avec une caméra qui détecte elle-même les
personnes (Tapo…) et l'annonce à Home Assistant :

```yaml
alias: Personne vue par la Tapo
triggers:
  - trigger: state
    entity_id: binary_sensor.tapo_personne
    to: ["on", "off"]
actions:
  - action: mqtt.publish
    data:
      topic: rustnvr/entree/event/create
      payload: "{{ trigger.to_state.state | upper }}"
mode: queued
```

**Tout enregistrer quand l'alarme est armée** (« Sur mouvement » le reste du
temps) :

```yaml
alias: Enregistrement selon l'alarme
triggers:
  - trigger: state
    entity_id: alarm_control_panel.maison
actions:
  - action: select.select_option
    target:
      entity_id: select.jardin_mode_d_enregistrement
    data:
      option: >-
        {{ 'Continu' if is_state('alarm_control_panel.maison', 'armed_away') else 'Sur mouvement' }}
```

**Caméra hors ligne depuis 5 minutes**, **disque presque plein** :

```yaml
alias: Caméra hors ligne
triggers:
  - trigger: state
    entity_id: binary_sensor.jardin_connexion
    to: "off"
    for: "00:05:00"
actions:
  - action: notify.mobile_app_mon_telephone
    data:
      message: La caméra Jardin ne répond plus depuis 5 minutes.
```

```yaml
alias: Disque RustNVR presque plein
triggers:
  - trigger: numeric_state
    entity_id: sensor.rustnvr_disque_des_enregistrements
    above: 90
actions:
  - action: notify.mobile_app_mon_telephone
    data:
      message: "Disque des enregistrements à {{ states('sensor.rustnvr_disque_des_enregistrements') }} %."
```

Le switch de détection a le même effet que la case de l'interface : le
réglage est enregistré et survit au redémarrage. Couper la détection
n'arrête pas l'enregistrement continu ; une caméra « sur mouvement »
n'enregistre plus tant que la détection est coupée.

## 6. Limites

- Pas de relecture dans les cartes Home Assistant : ouvrez l'interface
  RustNVR, dans la barre latérale (voir plus haut) ou par une carte bouton
  avec une action `url`.
- Les noms des entités sont en français (Home Assistant ne les traduit pas).
- Le mode d'enregistrement ne se change que pour les caméras ajoutées depuis
  l'interface (celles de `config.toml` restent comme le fichier le dit).
- Seules « Personne », « Véhicule », « Animal » et « Dernière personne » sont
  des entités : le détail des objets reconnus est dans le message MQTT
  `event`, et leur image dans `rustnvr/<caméra>/<objet>/snapshot` (à
  déclarer soi-même comme caméra MQTT).
