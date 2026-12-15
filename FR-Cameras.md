# Caméras

[English](EN-Cameras)

RustNVR lit les caméras IP en **RTSP**, en H.264 ou H.265, avec leur son AAC
ou G.711 (converti en Opus). Il enregistre le flux tel quel, sans le
décoder : une caméra ne coûte presque rien au processeur.

Chaque caméra a sa **page** (réglages, onglet **Détection** avec les zones et
les time-lapses, onglet **Enregistrements**) : un clic sur sa vignette dans la
vue d'ensemble, ou sur son nom dans **Caméras** (en couleur, avec « › » depuis
la 2026.12.02) l'ouvre.

## Ajouter une caméra

**Caméras → Rechercher sur le réseau** : RustNVR cherche les caméras ONVIF et
les ports RTSP ouverts de votre réseau. Avec l'identifiant et le mot de
passe de la caméra, il lit ses adresses de flux (ONVIF), ou essaie les
chemins habituels des fabricants, puis préremplit le formulaire.
*(Depuis la 2026.12.01)* Les chemins sont aussi essayés quand ONVIF refuse le
mot de passe (fréquent sur les enregistreurs Dahua, où ONVIF a ses propres
comptes), et les sonnettes **Doorbird** sont reconnues. Derrière un
enregistreur (NVR), la recherche trouve le canal 1 : pour les autres
caméras, changez `channel=1` en `channel=2`, `3`… dans l'adresse.

Ou **Ajouter une caméra** à la main :

| Champ | À savoir |
|---|---|
| Nom | affiché partout ; l'**identifiant technique** (lettres minuscules, chiffres, `-`, `_`) sert aux noms de dossiers et ne change plus ensuite |
| URL RTSP du flux principal | par exemple `rtsp://192.168.1.20:554/Streaming/Channels/101` ; sans identifiant dans l'adresse |
| Identifiant, mot de passe | ceux de la caméra ; jamais réaffichés ni renvoyés par le serveur |
| URL du sous-flux (facultatif) | le flux en basse définition : le direct et la détection de mouvement s'en servent, beaucoup plus légers |
| Transport | **RTSP sur TCP** (conseillé) ; RTP sur UDP est expérimental |
| Quand enregistrer | **En continu**, ou **Seulement sur mouvement** (avec les secondes d'avant) |
| Enregistrer le son | si la caméra envoie de l'AAC ou du G.711 |
| Points de stockage, Conserver (jours), Taille max. (Go) | où vont les vidéos de cette caméra, et sa propre rétention (vide : celle du point de stockage) |
| Port ONVIF (facultatif) | pour piloter une caméra motorisée (PTZ) |

**Tester la connexion** se connecte à la caméra, montre les flux annoncés
(codec, taille, son) et un aperçu en direct, avant d'enregistrer quoi que ce
soit. Une caméra ajoutée depuis l'interface **n'enregistre pas par défaut** :
cochez « Enregistrer les vidéos » quand tout est prêt.

Les caméras ajoutées dans l'interface se modifient et se suppriment sans
redémarrage. Celles déclarées dans `config.toml` restent modifiables
uniquement dans ce fichier ([exemple commenté](https://github.com/Guiyomee/RustNVR/blob/main/config.example.toml)).

## Mettre une caméra en pause *(depuis la 2026.11.07)*

Le bouton **Mettre en pause** (page de la caméra, ou ⏸ dans la liste des
caméras) arrête la caméra comme si elle était désactivée : ni connexion, ni
enregistrement, ni détection, ni direct. La pause n'est **pas enregistrée** :
elle dure jusqu'à **Reprendre**, ou jusqu'au prochain redémarrage de
RustNVR. Elle marche pour toutes les caméras, celles de `config.toml`
comprises. Pratique pour une caméra d'intérieur quand vous êtes à la maison.

Dans Home Assistant, l'interrupteur **Caméra active** de chaque caméra fait
la même chose : voir [Home Assistant](FR-Home-Assistant).

## Redémarrer une caméra *(depuis la 2026.11.07)*

Une caméra qui se fige peut être redémarrée depuis RustNVR : bouton
**Redémarrer la caméra** sur sa page (avec confirmation), ou bouton du même
nom dans Home Assistant. Il passe par ONVIF : le **port ONVIF** de la caméra
doit être réglé (comme pour la PTZ) et son compte doit être **administrateur
de la caméra**, sinon elle refuse et RustNVR affiche la raison. Comptez une à
deux minutes sans image.

## Fiche de la caméra *(depuis la 2026.11.07)*

Onglet **Informations techniques** → **Fiche de la caméra** : fabricant,
modèle, firmware, numéro de série et matériel, tels que la caméra les donne
par ONVIF (port ONVIF réglé). Ils sont lus au démarrage ; le bouton ↻ les
relit, par exemple après une mise à jour du firmware. Home Assistant les
affiche aussi sur l'appareil de la caméra.

## Vision nocturne *(depuis la 2026.11.07)*

Quand une caméra passe en infrarouge, son image devient noir et blanc.
RustNVR le mesure chaque minute sur une toute petite image, pour toutes les
marques, sans IA : la caméra affiche **Vision nocturne** (🌙) et Home
Assistant a un capteur du même nom. Une caméra à vision nocturne **en
couleur** (projecteur, « starlight ») reste en « jour » : c'est voulu.

## Ordre des caméras *(depuis la 2026.11.08)*

Sur la vue d'ensemble, un administrateur range les caméras en glissant leur
vignette par la poignée. L'ordre est gardé par RustNVR : le même sur
l'ordinateur, le téléphone et pour tous les comptes, et sur toutes les pages
(Lecture, Événements…). « Ordre par défaut » revient à celui de la
configuration. Le nombre de caméras par ligne, lui, reste propre à chaque
appareil.

*(Depuis la 2026.12.01)* Le bouton **œil**, à côté de la poignée, **masque
une caméra de la vue d'ensemble** : par exemple le second objectif d'une
Reolink TrackMix, qui ne fait que zoomer sur le premier. Le choix vaut pour
tous les appareils ; la caméra continue d'enregistrer et reste dans Lecture,
Vidéos, Événements, les notifications et le mur d'écrans. Le bouton « N
caméras masquées », dans la barre au-dessus des vignettes, les réaffiche le
temps de les remettre ; si toutes sont masquées, l'accueil le dit et propose
de les afficher.

*(Depuis la 2026.12.01)* Pendant un mouvement, un petit pictogramme à côté de
« REC » (un personnage, une voiture, un chien, un chat…) montre ce que l'IA
reconnaît en ce moment, sur la vignette et sur la page de la caméra.

## La page d'une caméra

- **Direct** : la vidéo dans le navigateur, ≈ 0,5 s de retard, sans
  réencodage. Option « Faible latence » (WebRTC, réseau local seulement).
- **Enregistrements** : la journée de la caméra sur une timeline.
- **Détection** : zones, masques, lignes de passage, objets à reconnaître
  (voir [Détection et IA](FR-Detection-et-IA)).
- **Configuration** et **Informations techniques** : réglages, état RTSP,
  débit, images perdues, reconnexions.

**Lecture** (menu de gauche) relit plusieurs caméras ensemble,
synchronisées, de ×1 à ×8, et **Mur d'écrans** affiche toutes les caméras en
plein écran. Touchez une caméra du mur pour l'afficher seule, avec son son
s'il y en a ; touchez-la encore, ou faites « retour », pour revenir au mur
*(depuis la 2026.11.09)*. Le bouton ⚙ du mur choisit les caméras affichées, le
nombre par ligne et l'agrandissement de la caméra en mouvement ; *(depuis la
2026.11.09)* un administrateur les règle pour tous les écrans, le panneau
Home Assistant compris. Une adresse comme `/mur?cameras=garage,entree` garde
ses propres réglages sur un écran (favori d'une tablette).

Pour un écran réservé au mur, **Paramètres → Général → Page d'accueil**
choisit la page que ce navigateur ouvre à l'adresse de RustNVR : vue
d'ensemble, mur d'écrans, événements, images ou lecture *(depuis la
2026.11.09)*. Le choix est gardé par le navigateur, comme le thème ; le menu
« Vue d'ensemble » y mène toujours. Dans Home Assistant, l'app RustNVR Proxy
a la même option pour tous les appareils (voir
[Home Assistant](FR-Home-Assistant)).

## Sur téléphone *(depuis la 2026.11.11)*

Sur un téléphone, le menu est une barre en bas de l'écran : **Accueil**,
**Événements**, **Lecture**, et **Plus** pour toutes les autres pages.
L'accueil montre une caméra en grand, en direct, et les autres en petites
images sous elle (une nouvelle image toutes les 15 secondes) : touchez-en
une pour l'afficher en grand. Sans choix de votre part, la caméra en grand
est la première où il y a du mouvement. Viennent ensuite les événements
du jour et le stockage.

## Navigateurs et H.265

Beaucoup de navigateurs ne décodent pas le H.265. RustNVR convertit alors le
direct et la relecture en H.264 avec FFmpeg, sur la carte graphique si elle
est disponible (Intel / AMD par VAAPI, NVIDIA par NVENC), sinon sur le
processeur. Réglage : Paramètres → Réseau → « Convertir sur la carte
graphique quand c'est possible ».

## Webcam USB

**Caméras → Ajouter → Webcam USB** : la liste montre les webcams du serveur
avec leurs formats. Leur image est encodée en H.264 par FFmpeg (ou copiée si
la webcam envoie déjà du H.264), puis enregistrée et analysée comme une
caméra RTSP. Pas de son pour l'instant.

Sous Docker, donnez la webcam au conteneur, avec le groupe `video` de l'hôte
(`getent group video`, souvent 44) :

```yaml
services:
  rustnvr:
    devices:
      - /dev/video0:/dev/video0
    group_add:
      - "44"
```

Sous Proxmox : `pct set <ctid> -dev1 /dev/video0,gid=44`, redémarrez le
conteneur, puis `pct exec <ctid> -- /usr/local/bin/rustnvr-update`.

## Caméras motorisées (PTZ)

Renseignez le **port ONVIF** de la caméra (souvent 80, 8000 ou 8899) : le
direct affiche des flèches et le zoom (à maintenir), la vitesse, et les
positions enregistrées (aller à une position, en ajouter, en supprimer). Les
positions sont aussi proposées dans Home Assistant. Réservé aux
administrateurs.

## Republication RTSP

Une caméra n'accepte souvent que quelques connexions. RustNVR peut
**republier** ses flux, sans les convertir, pour Home Assistant, Frigate ou
VLC : la caméra ne voit alors qu'une connexion.

1. **Paramètres → Réseau → Republication RTSP** : activez-la. Elle écoute sur
   `127.0.0.1:8554` (la machine seule) ; pour une autre machine, mettez
   `0.0.0.0:8554` **avec** un identifiant et un mot de passe.
2. Les adresses s'affichent dans l'onglet Configuration de chaque caméra :

```
rtsp://<machine-rustnvr>:8554/<caméra>        flux principal
rtsp://<machine-rustnvr>:8554/<caméra>/sub    sous-flux
```

Le client doit utiliser **RTSP sur TCP**. Une caméra peut avoir son propre
identifiant et mot de passe de republication (dans sa fiche). Sous Docker en
réseau « bridge », publiez aussi le port `8554`.
