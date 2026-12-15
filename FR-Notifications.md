# Notifications

[English](EN-Notifications)

**Paramètres → Webhooks → Ajouter un webhook**, puis choisissez le **Type** en
tête du formulaire :

| Type | Pour |
|---|---|
| **Webhook (JSON)** | n8n, Node-RED, Home Assistant, un script : l'événement complet en JSON |
| **Discord** | un message dans un salon |
| **ntfy** | une notification sur le téléphone (appli ntfy), depuis ntfy.sh ou votre propre serveur |
| **Telegram** | un message d'un bot |

> ntfy, Telegram et le choix du type existent depuis la **2026.11.07**.
> Avant, une adresse Discord était reconnue toute seule et toute autre
> adresse recevait le JSON.

Discord, ntfy et Telegram reçoivent un message lisible : un titre
(« Personne · Jardin »), le détail (objets et scores, zones, durée…) et
l'image jointe. Le bouton **Essayer** envoie un message d'essai tout de suite.

## Ce qui déclenche un appel

À cocher pour chaque webhook :

| Type d'appel | Quand |
|---|---|
| Mouvement | début d'un mouvement, avec l'image (≈ 1 s après) |
| Objets reconnus | l'IA a reconnu un objet, image encadrée |
| Fin de l'événement | durée et objets, sans image |
| Passage de ligne | une ligne de passage franchie |
| Stockage dégradé | un NAS non monté, en lecture seule ou qui ne répond plus ; puis rétabli |
| Caméra hors ligne / rétablie | plus d'image depuis 1 minute, puis de nouveau en ligne ; *depuis la 2026.11.10*, aussi une image figée depuis 5 minutes ou masquée depuis 1 minute ([détection](FR-Detection-et-IA)) |
| Erreur d'enregistrement | une caméra n'arrive plus à écrire (disque plein…), puis rétablie au segment suivant (*depuis la 2026.11.07*) |
| IA en panne / rétablie | la reconnaissance d'objets a échoué 3 fois de suite (serveur d'IA arrêté, modèle illisible), puis remarche (*depuis la 2026.11.10*) |
| Clip prêt | webhooks JSON seulement : le clip vidéo de l'événement terminé est prêt, avec son adresse `clip_url` (Paramètres → MQTT → « Clips des événements », voir [Home Assistant](FR-Home-Assistant)) (*depuis la 2026.12.02*) |
| Time-lapse prêt | webhooks JSON seulement : une vidéo d'un time-lapse au choix est prête (`rule_name`, `video`, `path`, `url` sans compte avec les clips des événements, voir [Stockage](FR-Stockage)) (*depuis la 2026.12.02*) |

Filtres : **Caméras** (aucune cochée : toutes) et **Objets** (aucun : tous
les événements ; sinon seulement les objets reconnus cochés, sans les simples
mouvements). « Joindre l'image » se coche ou se décoche par webhook.

**Couper les notifications d'une caméra** *(depuis la 2026.11.09)* : dans la
fiche de la caméra, onglet **Détection**, décochez « Envoyer les
notifications de cette caméra ». Elle continue d'enregistrer et garde ses
événements ; seules les notifications de ses mouvements, objets et passages
s'arrêtent, les pannes passent toujours. Dans Home Assistant, c'est
l'interrupteur **Notifications** de la caméra : une automatisation peut
par exemple couper le garage quand quelqu'un est à la maison et le
rallumer quand tout le monde est parti (`zone.home` compte les personnes
présentes) :

```yaml
automation:
  - alias: Garage, notifications seulement en mon absence
    triggers:
      - trigger: state
        entity_id: zone.home
    actions:
      - action: >-
          {{ 'switch.turn_off' if trigger.to_state.state | int(0) > 0
             else 'switch.turn_on' }}
        target:
          entity_id: switch.garage_notifications
```

**Programmation** *(depuis la 2026.11.08)* : des plages (jours et heures)
limitent l'envoi des détections (mouvement, objets, passages), par exemple
seulement la nuit ou quand vous travaillez. Un événement suit l'heure à
laquelle il commence. Les pannes (stockage, caméra, enregistrement) passent
toujours.

Une adresse lente ou injoignable ne retarde ni RustNVR ni les autres
webhooks : chacun a sa file, un délai de 10 s et un nouvel essai après 5 s.
Le journal ne montre jamais l'adresse complète ni les jetons.

## Personnaliser les messages *(depuis la 2026.11.07)*

Dans chaque webhook Discord, ntfy ou Telegram, **Personnaliser les
messages** : un titre et un texte pour chaque type d'appel coché. Laissés
vides, ils gardent le message habituel, montré en exemple. Les variables
entre accolades sont remplacées :

| Pour | Variables |
|---|---|
| Tous | `{camera}`, `{heure}`, `{date}` |
| Mouvement, objets, fin | `{objet}`, `{objets}`, `{plaque}` (plaques lues, depuis la 2026.11.11), `{zones}`, `{duree}` (fin) |
| Passage de ligne | `{ligne}`, `{sens}`, `{compte}`, `{objet}` |
| Stockage | `{stockage}`, `{etat}`, `{erreur}` |
| Caméra | `{etat}` (« hors ligne », « figée », « masquée », « rétablie »), `{erreur}`, `{duree}` |
| Enregistrement | `{etat}`, `{erreur}`, `{echecs}`, `{duree}` |
| IA | `{etat}` (« en panne », « rétablie »), `{erreur}`, `{echecs}`, `{duree}` |

Exemple : titre `{objet} devant {camera}`, texte `{heure} · {zones}`. Sur
ntfy, chaque type d'appel peut avoir sa **priorité** (de 1, sans
notification, à 5, urgente) ; sur Telegram, être envoyé **sans son**.

**Au plus une notification toutes les X minutes par caméra** (tous les
webhooks) : le premier événement d'une caméra est envoyé en entier, les
suivants sont sautés pendant ce délai. Pratique quand quelqu'un traîne devant
la caméra. Les pannes (stockage, caméra, enregistrement) passent toujours.

## Vidéo de l'événement *(depuis la 2026.11.08)*

Pour Discord, ntfy et Telegram, « Envoyer aussi une courte vidéo » ajoute un
second message avec quelques secondes de l'événement (de 2 s avant son début
à 15 s au plus). Il arrive environ une minute après la photo : RustNVR attend
que l'enregistrement de ce moment soit fini. La vidéo est légère (H.264,
480 lignes) et les masques de confidentialité y sont noircis. Il faut
FFmpeg (déjà là avec Docker et l'archive).

## Regrouper les trajets *(depuis la 2026.11.10)*

Avec les trajets entre caméras (page Détection et IA), la case « Regrouper
les trajets » d'une notification évite d'en recevoir une par caméra quand
quelqu'un passe devant la sonnette, puis l'entrée, puis le salon :

- la première caméra prévient tout de suite, comme d'habitude ;
- les caméras suivantes du trajet se taisent ;
- à la fin du trajet, un seul message le résume : « Trajet · Personne »,
  « Sonnette → Entrée → Salon », l'heure, arrivée ou départ, la durée.

Si « Envoyer aussi une courte vidéo » est cochée, ce message arrive avec la
vidéo du trajet : les caméras à la suite, chacune au moment où elle voit la
personne, avec un bandeau « caméra · heure » et le son des caméras qui en
enregistrent (un silence pendant les autres). La vidéo de la première caméra
seule n'est alors plus envoyée. Elle arrive environ une minute après la fin
du trajet (le temps que les enregistrements soient finis).

La case est décochée par défaut : chaque notification choisit. Elle sert
aux notifications d'objets (« Objets reconnus ») ; une notification de
simple mouvement peut encore arriver d'une caméra suivante.

## Discord

1. Dans Discord : **Paramètres du salon → Intégrations → Webhooks → Nouveau
   webhook**, puis **Copier l'URL du webhook**.
2. Dans RustNVR : Type **Discord**, collez l'adresse
   (`https://discord.com/api/webhooks/…`), cochez les types d'appel,
   **Essayer**, puis **Enregistrer**.

## ntfy

ntfy envoie des notifications sur le téléphone (Android, iOS) par une simple
requête HTTP. Il tourne sur ntfy.sh (gratuit) ou dans un conteneur chez vous :
les images de vos caméras restent alors sur votre réseau.

1. Installez l'appli **ntfy** et abonnez-vous à un **sujet** au nom difficile
   à deviner, par exemple `maison-a7k2p9` (sur ntfy.sh, le nom du sujet sert
   de mot de passe).
2. Dans RustNVR : Type **ntfy**, adresse du sujet
   `https://ntfy.sh/maison-a7k2p9` (ou `https://ntfy.mondomaine/maison`).
3. Serveur protégé : un **jeton d'accès** (`tk_…`, créé avec
   `ntfy token add`), envoyé en `Authorization: Bearer`.

Une panne (stockage, caméra, enregistrement) arrive en priorité haute avec 🚨,
le retour à la normale avec ✅.

## Telegram

1. Dans Telegram, écrivez à **@BotFather** : `/newbot`, un nom, puis il donne
   le **jeton du bot** (`123456789:AAH…`).
2. Écrivez une fois à votre nouveau bot (ou ajoutez-le à un groupe).
3. Trouvez l'**identifiant de la conversation** : **@userinfobot** donne le
   vôtre, ou ouvrez `https://api.telegram.org/bot<jeton>/getUpdates` après
   avoir écrit au bot (`"chat":{"id":…}` ; un groupe a un identifiant
   négatif). Un canal public : `@nom_du_canal`.
4. Dans RustNVR : Type **Telegram**, le jeton et l'identifiant, **Essayer**.

## Webhook JSON (n8n, Node-RED, script…)

RustNVR envoie un `POST` avec ce JSON :

```json
{ "type": "motion",
  "camera": "jardin", "camera_name": "Jardin",
  "event": { "id": 42, "kind": "motion", "start_ms": 1793607714212, "end_ms": null,
             "score": 0.31, "zones": ["Allée"],
             "objects": [{ "label": "person", "score": 0.87, "bbox": [0.2, 0.3, 0.4, 0.9], "zone": "Allée" }] },
  "image": "data:image/jpeg;base64,…",
  "rustnvr": "2026.11.11" }
```

`type` vaut `motion`, `objects`, `end` ou `test`. Les passages, le stockage,
les caméras, leur image, les erreurs d'enregistrement et l'IA ont leurs
propres corps (`"type": "crossing"`, `"storage"`, `"camera"`, `"picture"`,
`"recording"`, `"ai"`), décrits dans
[API_CONTRACT.md](https://github.com/Guiyomee/RustNVR/blob/main/API_CONTRACT.md).

## Et avec Home Assistant ?

Si vous avez Home Assistant, son appli mobile peut aussi vous prévenir avec
l'image d'un événement, par une automatisation sur les entités MQTT de
RustNVR : voir [Home Assistant](FR-Home-Assistant).
