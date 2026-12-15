# Enregistrement et stockage

[English](EN-Storage)

## Comment RustNVR enregistre

- Le flux de la caméra est écrit **tel quel** en MP4 fragmenté, sans être
  décodé ni réencodé, en segments d'une durée réglable, coupés sur une image
  clé.
- Chaque segment est d'abord écrit en `.mp4.part`, mis sur disque, puis
  renommé : une coupure de courant laisse au pire un segment partiel, réparé
  automatiquement au démarrage suivant.
- **Les fichiers sont la référence** :
  `<dossier>/<caméra>/<AAAA-MM-JJ>/<AAAAMMJJTHHMMSS.mmmZ>.mp4` (heure UTC).
  Ce sont des MP4 ordinaires, lisibles sans RustNVR (VLC, FFmpeg).

Par caméra, **Quand enregistrer** :

- **En continu** : tout le temps ;
- **Seulement sur mouvement** : chaque événement, avec les secondes d'avant
  (5 s par défaut, gardées en mémoire) et d'après. Il faut que la détection
  de mouvement soit active sur la caméra (voir [Détection et IA](FR-Detection-et-IA)).

L'enregistrement ne dépend jamais de la détection ni de l'IA : une panne de
celles-ci n'arrête pas les vidéos.

## Points de stockage

**Paramètres → Stockage** liste les points de stockage. Chaque caméra
enregistre sur un ou plusieurs d'entre eux (dans sa fiche) ; le point « par
défaut » sert aux nouvelles caméras.

| Type | Comment |
|---|---|
| **Disque local** | le dossier des enregistrements |
| **Dossier / partage NAS monté** | un partage SMB ou NFS monté dans le système (fstab), écrit directement |
| **S3** (Amazon, MinIO, Backblaze, Wasabi…) | segments terminés envoyés un par un depuis un dossier d'attente local |
| **SFTP** | idem, vers un serveur SSH ; clé du serveur vérifiée |

**NAS : cochez « Partage réseau monté obligatoire ».** RustNVR vérifie alors
que le partage est vraiment monté avant d'écrire : sans cela, un NAS absent
laisserait RustNVR remplir le dossier vide du disque système. Pendant une
panne du NAS, l'enregistrement **se replie sur le disque local**, puis
reprend sur le NAS à son retour. *(Depuis la 2026.11.08)* Le segment en
cours au moment de la panne n'est pas perdu : sa fin continue sur le disque
local, et son début, déjà sur le NAS, est récupéré quelques minutes après le
retour du NAS. L'interface (cloche), MQTT et les
[notifications](FR-Notifications) signalent un stockage dégradé.

Sous Docker, montez le partage sur l'hôte, ajoutez-le aux `volumes` (par
exemple `/mnt/nas/rustnvr:/nas`), donnez le dossier au compte 1000
(`sudo chown -R 1000:1000 /mnt/nas/rustnvr`), puis déclarez `/nas`. Sous
Proxmox, l'option `--smb` du script d'installation fait tout cela.

*(Depuis la 2026.12.02)* Si RustNVR refuse le dossier, le message dit
pourquoi : **le dossier n'existe pas** (créez-le, RustNVR ne le crée pas),
**permission refusée** (le compte de RustNVR, uid 1000 sous Docker, n'a pas
le droit d'y écrire : `chown`, ou pour un partage SMB les options `uid=1000`,
`gid=1000` du montage), **lecture seule** ou **disque plein**.

**Dans Home Assistant OS** (l'app RustNVR), c'est Home Assistant qui monte
le NAS (Synology, QNAP…) :

1. **Paramètres → Système → Stockage → Ajouter un stockage réseau** dans
   Home Assistant : usage **« Médias »**, un nom (par exemple `nas`),
   l'adresse du NAS et son dossier partagé (SMB ou NFS) ;
2. dans RustNVR, **Paramètres → Stockage → Ajouter un point de stockage**,
   type « Dossier / partage NAS monté », dossier **`/media/nas`** (le nom choisi à l'étape 1) ; mettez-le par défaut
   ou choisissez-le caméra par caméra.

Avec l'app 2026.12.01, RustNVR ne peut pas écrire sur ce partage (« RustNVR
ne peut pas écrire dans /media/nas »), quels que soient les droits donnés
sur le NAS : Home Assistant le monte pour son seul compte principal. La
version suivante de l'app corrige cela.

Sans NAS, l'app enregistre dans `/media/rustnvr`, le dossier « Médias » de
Home Assistant (pas compris dans les sauvegardes de Home Assistant).

## Rétention

Par point de stockage et, si besoin, par caméra :

- **Conserver (jours)** : les vidéos plus anciennes sont supprimées ;
- **Taille max. (Go)** : les plus anciennes partent au-delà ;
- **Espace libre min. (Go)** : réserve gardée sur le disque.

Appliquée toutes les 10 minutes. S3 et SFTP n'ont pas de rétention côté
distant : utilisez les règles de cycle de vie du bucket, ou un nettoyage sur
le serveur.

## Relire, exporter, protéger, noter, supprimer

- **Lecture** : timeline par jour, plusieurs caméras synchronisées, vitesses
  ×1 à ×8, segments enchaînés sans pause. *(depuis la 2026.11.11)* À droite des
  vidéos, « Dans cette période » liste les événements de la partie de
  timeline affichée : un clic fait sauter toutes les caméras à cet instant,
  5 s avant ; « Événement suivant » et ‹ passent d'un événement à l'autre.
  Zoom de la timeline : 24 h, 6 h, 1 h ou 10 min. Sur téléphone, les vidéos
  sont sur deux colonnes et la liste passe dessous.
- **Exporter** : un seul MP4 de la période choisie, copié tel quel ou
  converti en H.264 pour un lecteur sans H.265 (FFmpeg nécessaire).
- **Protéger** : la période choisie échappe à la rétention et à la réserve
  d'espace (31 jours au plus par protection), par exemple pour garder la
  preuve d'un incident.
- **Signet** *(depuis la 2026.11.08)* : une note sur le moment en cours de
  lecture (« livraison colis »). Il apparaît sur la timeline et dans la liste
  « Signets du jour » (bouton « Lire »), sur tous les appareils. Il ne
  protège pas la vidéo : combinez avec « Protéger » pour la garder.
- **Vidéos** *(depuis la 2026.11.11)* : les enregistrements d'une caméra,
  jour par jour, en vignettes (durée, taille, nombre d'événements, cadenas
  si la période est protégée). Cliquez pour regarder la vidéo en grand
  (← → pour passer aux autres) ou l'ouvrir dans Lecture.
- **Supprimer** *(depuis la 2026.11.11, administrateurs)* : la corbeille
  d'une vignette, au survol, dans **Vidéos** (un enregistrement),
  **Événements** (l'événement et son image, la vidéo reste) et **Images**,
  ou « Supprimer » (touche Suppr) dans la vidéo ou l'image ouverte. Une
  confirmation est demandée ; une période protégée ne se supprime pas
  (retirez d'abord sa protection), un événement en cours non plus.
- **Time-lapse quotidien** *(depuis la 2026.11.10)* : cochez « Time-lapse
  quotidien » dans l'onglet Détection de la caméra. Chaque nuit, RustNVR fait
  une vidéo d'environ 48 s de la veille (une image par minute
  d'enregistrement, masques de confidentialité appliqués, 720p), à basse
  priorité et une caméra à la fois. Elle se regarde et se télécharge dans
  l'onglet Enregistrements de la caméra, où « Préparer » en fait une pour un
  autre jour. Rangée dans `.timelapse/` du point de stockage, effacée au bout
  de 30 jours. FFmpeg nécessaire. La liste montre
  où il en est (« En attente », « En préparation… 42 % »), puis les boutons
  lecture et téléchargement ; un échec dit pourquoi, avec « Réessayer ».
  Le bouton ■ arrête un time-lapse en cours, le
  bouton 🗑 supprime une vidéo déjà faite.
- **Time-lapses au choix** *(depuis la 2026.12.02)* : onglet Détection,
  « Ajouter un time-lapse » (4 par caméra), en plus du quotidien. Quatre
  styles :
  - **Intervalle** : une image toutes les X secondes, minutes ou heures entre
    deux heures ; à cheval sur minuit si la fin est avant le début
    (21:00 → 07:00 : la nuit qui commence ce jour-là) ; mêmes heures : toute
    la journée ;
  - **Même heure chaque jour** : une image par jour (saisons, chantier) ;
  - **Seulement l'action** : les moments avec un événement de détection,
    entre deux heures ;
  - **Journée complète** : de minuit à minuit, une image toutes les X (comme
    le time-lapse quotidien, mais avec vos réglages).

  Chacun fait **une vidéo par jour, semaine, mois, trimestre, semestre ou
  année**, avec sa
  définition, sa vitesse (images par seconde) et sa durée de conservation ;
  l'éditeur estime le nombre d'images, la durée et la place. Chaque nuit,
  une fois ses heures passées, RustNVR prend les images du jour dans les
  enregistrements (images clés seulement, masques appliqués, basse
  priorité) ; la vidéo est faite le jour où la période finit, puis les
  images sont effacées. Les vidéos se regardent dans l'onglet
  Enregistrements, un onglet par time-lapse. « Préparer… » fait une vidéo
  tout de suite pour un jour choisi : le time-lapse quotidien, un de ceux
  enregistrés (la vidéo de la période de ce jour, avec les jours déjà
  passés), ou un **« Sur mesure »** réglé sur le moment, sans l'enregistrer
  (rangé dans l'onglet « À la demande », gardé 30 jours). Une caméra qui
  n'enregistre que sur mouvement laisse des trous : la vidéo saute les
  heures sans enregistrement, l'éditeur le rappelle pour une telle caméra,
  et la liste des vidéos indique « enregistré N % des heures ». Images et
  vidéos sont
  rangées dans `.timelapse/` du point de stockage où la caméra enregistre
  (le NAS s'il y est) ; la liste montre l'avancement en pourcentage pendant
  la préparation. Chaque vidéo prête est
  annoncée à Home Assistant (sujet `rustnvr/<caméra>/timelapse`, voir
  [Home Assistant](FR-Home-Assistant)) et aux webhooks JSON (« Time-lapse
  prêt », voir [Notifications](FR-Notifications)).

## Sauvegarder la configuration

**Paramètres → Sauvegarde → Créer une sauvegarde** : un fichier `.rnvrbak`
chiffré par une **phrase secrète**, avec les caméras et leurs mots de passe,
le stockage, MQTT, l'IA, les webhooks, les zones et les lignes (et, depuis
la 2026.11.10, le mur et les flèches des trajets). Pour
restaurer (même page), RustNVR montre d'abord un aperçu, fichier par
fichier ; la restauration prend effet au redémarrage suivant. Pratique avant
une réinstallation ou un changement de machine (Docker → LXC par exemple).

**Sauvegarde automatique** *(depuis la 2026.11.10)*, même page : RustNVR
fait lui-même cette sauvegarde chaque jour, tous les 3 jours, chaque semaine
(conseillé)… dans le dossier `.rustnvr-backups` du stockage choisi, et n'en
garde que les dernières (4 par défaut). Choisissez de préférence le NAS :
la sauvegarde survit ainsi à la perte du disque du serveur. Un NAS non
monté n'est jamais remplacé par le disque local : la sauvegarde attend et
la page dit pourquoi. La phrase secrète est enregistrée sur le serveur
(`backup.ui.toml`, à côté de `config.toml`) ; notez-la aussi ailleurs, car
sans elle les fichiers sont illisibles. Pour restaurer, prenez un de ces
fichiers sur le NAS et passez par « Restaurer une sauvegarde ».

Les vidéos ne sont pas dans cette sauvegarde : ce sont des fichiers MP4
ordinaires, à copier comme tels.
