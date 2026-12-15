# Détection et IA

[English](EN-Detection-and-AI)

## Détection de mouvement

Sans IA : FFmpeg décode le **sous-flux** en petites images grises (320 px,
5 images par seconde), comparées à un fond qui s'adapte lentement. Coût
mesuré : ≈ 2,4 % d'un cœur par caméra. FFmpeg est nécessaire.

Elle s'active caméra par caméra : page de la caméra → onglet **Détection** →
« Détecter les mouvements sur cette caméra ».

- **Sensibilité** : de 1 (seulement les grands changements) à 100 (le
  moindre changement). Les changements d'éclairage d'ensemble sont ignorés.
- **Zones de détection** : des polygones dessinés sur l'image, chacun avec sa
  sensibilité. Avec des zones, rien ne compte en dehors ; sans zone, toute
  l'image compte. Le nom de la zone accompagne l'événement.
- **Masques de confidentialité** : des rectangles (fenêtre d'un voisin, rue)
  ou, *depuis la 2026.12.02*, des polygones (bouton « Polygone », puis cliquer
  les coins et « Terminer » ; un point orange se fait glisser pour ajuster
  un polygone, pendant le tracé comme après, ou un coin de rectangle pour le
  redimensionner), ignorés par la détection et noircis sur les
  images (vignettes, captures, notifications). Un polygone est noirci par
  fines bandes horizontales qui le recouvrent toujours entièrement : sur un
  bord en biais, le noir déborde un peu. La vidéo enregistrée, jamais
  réencodée, reste entière.

Chaque mouvement devient un **événement** : vignette, page Événements,
timeline de la lecture, MQTT et [notifications](FR-Notifications). Un
événement se termine quelques secondes après la fin du mouvement.

*(Depuis la 2026.11.08)* La page Événements cherche jusqu'à 30 jours d'un
coup, par objet reconnu et par zone (après avoir choisi une caméra). Sur la
timeline, un événement avec un objet reconnu est marqué en vert et nommé ; sa
vignette s'affiche au survol.

*(Depuis la 2026.12.02)* Un événement où l'IA a reconnu quelque chose
porte le nom de l'objet (« Voiture », « Personne »…) au lieu de
« Mouvement ». La page garde la caméra, la période et les types cochés d'une
visite à l'autre, dans le même navigateur.

*(Depuis la 2026.12.02)* **Supprimer beaucoup d'événements d'un coup** :
« Supprimer des événements… » (administrateur) ouvre une fenêtre avec les
filtres de la page, modifiables : caméra, période (les dernières heures ou
jours, ou « plus vieux que 7 / 30 jours »), type, zone, objets reconnus. Elle
affiche combien d'événements partiront. Avec l'IA, le type **« Mouvement
sans détection IA »**, choisi d'office, vide le bruit (ombres, pluie,
feuillage) en gardant les passages de personnes, de véhicules ou
d'animaux ; « Mouvement (avec ou sans détection IA) » prend tout. Deux clics
sur « Supprimer » ; les images partent avec, les vidéos et les événements
en cours restent (page Vidéos pour les vidéos).

*(Depuis la 2026.12.02)* **Choisir les événements un par un** :
« Sélectionner » (administrateur) met une case sur chaque événement. Un clic
coche l'événement au lieu d'ouvrir sa vidéo ; un trajet se coche en entier ;
« Tout sélectionner » prend ceux affichés. « Supprimer la sélection »
supprime les événements cochés après confirmation (1000 au plus à la fois) ;
les événements en cours ne se cochent pas, les vidéos restent.

Ombres, feuillage et pluie peuvent déclencher : baissez la sensibilité,
dessinez des zones, ou ajoutez l'IA pour ne garder que ce qui compte.

**Image figée ou masquée** *(depuis la 2026.11.10)* : pendant qu'elle
tourne, la détection remarque aussi une image qui ne change plus du tout
depuis 5 minutes (caméra bloquée qui envoie encore son flux) ou qui devient
d'un coup uniforme ou floue pendant 1 minute (objectif couvert, main devant
la caméra — reconnue depuis la 2026.11.11 —, lumière éteinte). La caméra porte alors un badge rouge, et les
[notifications](FR-Notifications) « Caméra hors ligne / rétablie » le
signalent, puis son retour. La nuit qui tombe peu à peu et l'infrarouge qui
s'allume ne comptent pas. Pour une pièce sombre où l'on éteint la lumière
le soir, décochez « Signaler une image figée ou masquée » dans l'onglet
Détection de la caméra. Hors des plages de sa programmation, rien n'est
regardé.

**Moins de faux mouvements la nuit** *(depuis la 2026.12.01)* : dans
l'onglet Détection de la caméra,
- **Ignorer les petites taches (pluie, neige, insectes, feuilles)** : seuls
  comptent les changements d'un seul tenant assez grands. Les gouttes, les
  insectes éclairés par l'infrarouge ou un tas de branches qui bouge au vent
  ne déclenchent plus ; une personne ou une voiture, même loin, reste
  détectée.
- **Seulement si l'IA reconnaît un objet** (avec l'IA) : un mouvement où
  l'IA ne voit rien (fil d'araignée devant l'objectif, insecte, ombre) ne
  fait ni notification ni événement, ni rien dans Home Assistant.
  L'enregistrement démarre quand même tout de suite.
  *(Depuis la 2026.12.02)* En dessous, **Effacer aussi la vidéo de ces
  mouvements** (caméra qui enregistre sur mouvement) : une fois le mouvement
  enregistré, sa vidéo est effacée si l'IA n'y a rien reconnu. Il ne reste
  que les enregistrements avec une personne, un véhicule ou un animal ; une
  vidéo partagée avec un autre événement, ou dans une période protégée,
  reste.

**Programmation** *(depuis la 2026.11.08)* : dans l'onglet Détection, des
plages (jours et heures, par exemple « tous les jours de 22:00 à 06:00 » ou
« samedi et dimanche, toute la journée ») limitent la détection de la
caméra. En dehors, les mouvements et les passages ne comptent pas : ni
événement, ni notification, et une caméra « sur mouvement » n'enregistre
pas. L'enregistrement continu et les événements manuels ne changent pas.
Sans plage, la détection fonctionne tout le temps.

**Mettre en pause toute la détection** (mode « présent ») : l'interrupteur
« Détection (toutes les caméras) » de Home Assistant (ou MQTT). L'interface
affiche alors un bandeau avec un bouton « Reprendre ». La pause survit au
redémarrage ; pendant la pause, les caméras « sur mouvement » n'enregistrent
rien.

## Lignes de passage

Onglet Détection → **Lignes de passage** (4 par caméra) : cliquez deux points
sur l'image (portail, porte, allée). Chaque passage est compté :

- **Sens** : les deux, le sens de la flèche, ou le sens inverse ;
- **Objets** : avec l'IA, un passage ne compte que si l'un des objets cochés
  (par exemple « Personne ») est vu sur la ligne ;
- **Compter les présences** : la flèche indique l'entrée ; RustNVR compte
  qui est à l'intérieur (entrées moins sorties depuis minuit ou la remise à
  zéro).

Les compteurs s'affichent dans l'interface et dans Home Assistant (MQTT), et
un passage peut déclencher une notification.

## Trajets entre caméras *(depuis la 2026.11.10)*

Quand quelqu'un passe devant plusieurs caméras (sonnette, puis entrée, puis
salon), RustNVR peut regrouper ces événements en un seul **trajet**. Il faut
l'IA (plus bas) : seuls les événements où un objet est reconnu comptent.

**Paramètres → Trajets** : indiquez quelle caméra peut suivre quelle autre,
une flèche à la fois. Par exemple :

```
Sonnette → Garage
Sonnette → Entrée
Garage   → Entrée
Entrée   → Salon
```

Tout parcours qui suit les flèches est reconnu, entier ou en partie
(Sonnette → Entrée → Salon, ou Garage → Entrée). Pour chaque flèche :

- **Délai max** (30 s par défaut) : le temps le plus long entre la fin de
  l'événement sur la première caméra et le début de celui sur la suivante.
  Comptez large si l'on peut s'arrêter en chemin (poser des courses).
- **Aussi dans l'autre sens** (coché par défaut) : pour quelqu'un qui part.

*(Depuis la 2026.12.01)* Une caméra **au milieu** du trajet n'a pas besoin de
reconnaître la personne : un simple mouvement sur elle, dans les délais de
ses flèches, relie les deux caméras où la personne a été vue (Sonnette →
Garage → Jardin, même si l'IA ne voit personne de dos sur le garage). S'il y
a plusieurs mouvements possibles, RustNVR n'en prend aucun.

Un trajet ne relie que la même sorte d'objet (une personne puis une
personne). Si deux personnes passent en même temps et qu'on ne peut pas
savoir qui est qui, RustNVR ne relie rien plutôt que de se tromper. Les
caméras sont mises dans l'ordre où elles ont vu bouger, même quand l'IA
reconnaît la personne plus tard sur l'une d'elles.

Dans **Événements**, un trajet est une seule carte avec les images à la
suite et le parcours (« Sonnette → Entrée → Salon ») ; un clic l'ouvre dans
**Lecture**, ses caméras côte à côte, au moment où il commence. L'interface
affiche une notification quand le trajet est terminé. Le bouton
**Exporter** de la carte fait un seul MP4 du trajet : les caméras à la
suite, avec un bandeau « caméra · heure » et leur son (pour le garder ou
l'envoyer).

## Reconnaissance d'objets (IA, facultative)

Désactivée par défaut, et aucun modèle n'est fourni. L'IA n'analyse **que les
images des mouvements détectés** (5 au début de chaque événement), jamais le
flux en continu : elle dit ce qui bouge (personne, voiture, chien…).

*(Depuis la 2026.11.10)* **Pendant un mouvement long**, l'IA continue de
regarder : une image toutes les 30 s tant que le mouvement dure (au choix :
30 s, 1 min ou plus du tout). La pluie dans l'infrarouge, le vent dans les
arbres ou des phares peuvent faire durer un mouvement de longues minutes ;
sans cela, quelqu'un qui passe pendant ce temps ne serait pas reconnu. Coût
avec le modèle intégré : ≈ 4 % d'un cœur par caméra concernée, seulement
pendant ces mouvements.

**Paramètres → Intelligence artificielle**, deux fournisseurs :

| Fournisseur | Pour |
|---|---|
| **Intégrée** (YOLOX, exécuté par RustNVR) | rien d'autre à installer : bouton **Télécharger** (YOLOX-nano, 3,7 Mo, empreinte vérifiée), puis Enregistrer |
| **CodeProject.AI / DeepStack** | un serveur à part, utile surtout avec une carte NVIDIA ; plus mis à jour depuis décembre 2024 (DeepStack depuis 2022) |

Choisir un modèle intégré (un cœur de processeur de bureau) :

| Modèle | Temps par image | Résultat sur des images réelles |
|---|---|---|
| YOLOX-nano | ≈ 38 ms | personnes de jour ; manque des personnes de nuit |
| YOLOX-s | ≈ 410 ms | toutes les personnes, nuit comprise, sans fausse alerte : le meilleur compromis |
| YOLOX-m | ≈ 830 ms | plus sûr de lui, le plus gros raisonnable sans carte graphique |

*(Depuis la 2026.11.10)* Installé depuis l'archive (Debian, Proxmox),
RustNVR calcule avec **ONNX Runtime**, livré avec lui : **2 à 4 fois plus
vite** que les temps ci-dessus, avec les mêmes résultats (YOLOX-m ≈ 0,3 s
sur un i5-6500, YOLOX-s ≈ 1,7 s sur un Raspberry Pi 4). Paramètres →
Intelligence artificielle affiche « Calcul : CPU · ONNX Runtime ». L'image
Docker garde pour l'instant l'ancien moteur (« CPU · tract ») ; *(après
la 2026.12.01)* Paramètres → Intelligence artificielle le signale alors par
un avertissement, avec la marche à suivre. ONNX Runtime
répartit chaque image sur tous les cœurs du conteneur ou du LXC : plus il en
a, plus c'est rapide (YOLOX-m : 0,8 s avec 2 cœurs, 0,3 s avec 4). Pour en laisser un libre, sur un Raspberry Pi par exemple,
ajoutez `RUSTNVR_AI_THREADS=3` dans `/etc/rustnvr/rustnvr.env` puis
redémarrez RustNVR.

### Sur la puce graphique Intel *(depuis la 2026.11.12)*

Sur un processeur **Intel de 6e génération ou plus** (mini-PC, NUC, i3/i5/i7
avec puce intégrée, N100, Core Ultra), l'IA intégrée peut calculer sur la
**puce graphique** avec OpenVINO, le moteur d'Intel : environ **deux fois
plus vite**, et le processeur reste libre pour le reste (YOLOX-m : 180 ms au
lieu de 446 ms sur une puce HD 530).

1. Donnez la puce à RustNVR, comme pour la conversion vidéo :
   - **Docker** : `devices: ["/dev/dri:/dev/dri"]` et `group_add` avec le
     groupe `render` de l'hôte (`getent group render`) ;
   - **LXC Proxmox** : `pct set <id> -dev0 /dev/dri/renderD128,gid=<gid du
     groupe render dans le LXC>`, puis redémarrez le LXC (le script Proxmox
     le fait avec l'option « puce graphique »).
     Si la puce arrive **après** l'installation de RustNVR, son service ne la
     voit pas encore (protection `PrivateDevices`) : lancez la mise à jour
     de RustNVR, qui le règle, ou ajoutez le fichier
     `/etc/systemd/system/rustnvr.service.d/devices.conf` contenant
     `[Service]` puis `PrivateDevices=no`, puis `systemctl daemon-reload &&
     systemctl restart rustnvr`.
2. **Paramètres → Intelligence artificielle → Calcul** : bouton
   **Télécharger**. Il prend OpenVINO (85 Mo) et, si la machine ne l'a pas,
   le **pilote de calcul d'Intel** (110 à 150 Mo selon la puce), rangés dans
   le dossier de données : rien n'est installé dans le système, ça marche
   aussi sous Debian 13 et dans Docker.
3. Laissez **Automatique** (le choix par défaut), puis **redémarrez
   RustNVR**. « Calcul » affiche alors « GPU Intel · OpenVINO ». « Processeur
   seulement » laisse la puce aux conversions vidéo. Quand une nouvelle
   version de RustNVR apporte un OpenVINO ou un pilote plus récent, le
   bouton devient **Mettre à jour**.

Si la puce est perdue en route (rendue à une VM, pilote planté), la
reconnaissance passe d'elle-même sur le processeur après 3 échecs, puis
réessaie la puce toutes les 10 minutes et y revient dès qu'elle répond :
rien à redémarrer.

Le premier démarrage sur la puce prend quelques secondes de plus (la puce
prépare le modèle, une fois pour toutes) ; la mémoire de RustNVR augmente
d'environ 350 Mio (pilote d'Intel). Si la puce ne répond pas, RustNVR
calcule sur le processeur et le réglage dit ce qui manque (puce invisible,
accès refusé, puce trop ancienne). Sur **Debian 12** avec une puce de 12e
génération ou plus, installez plutôt le pilote de Debian (`apt install
intel-opencl-icd`) : RustNVR l'utilise alors sans rien télécharger.

Pour une carte **NVIDIA**, passez par CodeProject.AI (ci-dessus) ; il n'est
plus mis à jour depuis décembre 2024, mais reste pris en charge.

### Sur une carte NVIDIA *(depuis la 2026.12.01, en test)*

Avec une carte **NVIDIA** récente (génération Turing ou plus : GTX 16xx,
RTX 20xx et suivantes) et son pilote **580 ou plus récent** sur la machine,
l'IA intégrée peut calculer sur la carte avec **CUDA**. ⚠ Pas encore essayé
sur une vraie carte : vos retours sont les bienvenus.

1. Donnez la carte à RustNVR :
   - **Docker** : le NVIDIA Container Toolkit sur l'hôte, puis `gpus: all`
     dans `compose.yaml` (lignes prêtes en commentaire) ;
   - **LXC Proxmox** : le pilote sur l'hôte, la même version dans le LXC
     sans son module noyau (`./NVIDIA-Linux-x86_64-<version>.run
     --no-kernel-modules`) et les périphériques `/dev/nvidia*` transmis
     (lignes `lxc.cgroup2.devices.allow` et `lxc.mount.entry`, voir
     docs/AI.md) ;
   - **Debian** : le paquet `nvidia-driver` ; `nvidia-smi` doit voir la
     carte.
2. **Paramètres → Intelligence artificielle → Calcul** : le bloc **Carte
   NVIDIA** dit si la carte est prête, puis **Télécharger CUDA** (≈ 1,5 Go,
   paquets officiels de Microsoft et NVIDIA, rangés dans le dossier de
   données).
3. Laissez **Automatique**, puis **redémarrez RustNVR** : « Calcul »
   affiche « GPU NVIDIA ». En automatique, la carte NVIDIA passe avant la
   puce Intel.

Si la carte n'est pas prête, RustNVR calcule sur la puce Intel ou le
processeur, et le réglage dit ce qui manque.

### Sur un Google Coral *(depuis la 2026.11.12)*

Un **Google Coral** (clé USB Accelerator, ou carte M.2 / Mini PCIe) analyse
une image en une dizaine de millisecondes, le processeur reste libre. RustNVR
l'utilise directement, comme Frigate, sans CodeProject.AI ni Python.
Contribution de cddu33, essayée sur un vrai Coral USB.

1. Donnez le Coral à RustNVR :
   - **LXC Proxmox** : `rustnvr-lxc.sh --coral` (règle udev sur l'hôte, bus
     USB ou `/dev/apex_0` transmis) ;
   - **Docker** : `devices: ["/dev/bus/usb:/dev/bus/usb"]` (ou
     `/dev/apex_0` pour un Coral PCIe), avec la règle udev de
     `packaging/udev/60-rustnvr-coral.rules` sur l'hôte ;
   - **Debian** : `install.sh` pose la règle udev et installe libusb.

   *(Depuis la 2026.12.02)* Sur Debian et Proxmox, l'installation et les
   mises à jour donnent aussi au service l'accès aux périphériques
   (`PrivateDevices=no`) quand un Coral est là. Avant, sans carte
   graphique, le Coral restait en « accès refusé » : la mise à jour vers
   cette version suivie d'un second `rustnvr-update` le corrige.
2. **Paramètres → Intelligence artificielle → Google Coral (Edge TPU)** : le
   cadre montre les bibliothèques et les Coral vus. **Télécharger** le modèle
   SSDLite MobileDet (5,4 Mo), puis Enregistrer.
3. « Calcul » affiche « Coral USB · Edge TPU ».

Un Coral débranché est rouvert tout seul une fois rebranché. Il ne sert qu'à
un programme à la fois : arrêtez Frigate s'il l'utilise aussi. Depuis une
version précédente installée par l'archive, lancez `rustnvr-update` **deux
fois** (la première fois, c'est l'ancien script de mise à jour qui tourne).

Réglages utiles :

- **Confiance minimale** : 0,5 est un bon départ pour le modèle intégré ;
  un seuil **plus exigeant la nuit** évite les insectes et la pluie dans
  l'infrarouge. La nuit peut suivre des heures fixes, ou *(depuis la
  2026.11.08)* la **vision nocturne de chaque caméra** : le seuil de nuit
  s'applique dès qu'elle passe en noir et blanc, y compris un jour sombre ou
  dans un garage.
- **Objets à reconnaître** : globalement, puis par caméra (onglet Détection).
- **Objets par zone** : une personne ne compte que si ses pieds sont dans
  une zone où « Personne » est cochée ; quelqu'un sur le trottoir est ignoré.
- **Analyser** : montre ce que l'IA voit sur une capture d'une caméra.

**Photo pleine résolution de la caméra** *(depuis la 2026.11.10)* : par
défaut, l'image d'un événement vient du sous-flux (souvent 640 px de large).
Dans l'onglet Détection d'une caméra dont le port ONVIF est réglé, la case
« Photo pleine résolution de la caméra (ONVIF) » la fait demander à la
caméra elle-même, en pleine définition (masques appliqués) : vignette, IA,
notifications et images gardées sont plus nettes. **Taille** : 1280 px
(léger), 1920 px (conseillé) ou la taille d'origine de la caméra, plus
lourde mais utile pour zoomer sur un visage ou une plaque ; l'IA n'y gagne
rien, elle analyse en 640 px.
Le bouton **Essayer** montre la photo, sa taille et le temps que met la
caméra à la donner : à décider caméra par caméra. Toutes les caméras ne
donnent pas leur pleine définition en ONVIF : une EZVIZ H8c, par exemple,
ne donne que 768×432 pour un flux de 1920×1080 ; l'option n'apporte alors
rien. Une sonnette Reolink PoE, elle, donne 1920×1440, mais les Reolink
servent la photo par leur **port HTTP**, coupé par défaut : l'ouvrir dans
l'application Reolink (Réseau → Avancé → Réglage des ports → HTTP). Si la caméra ne la donne
pas en 3 s, ou la refuse, l'événement prend l'image habituelle et le
journal dit pourquoi.

*(Depuis la 2026.12.02)* **Regarder de plus près ce qui bouge peu**
(cochée par défaut) : le modèle réduit l'image avant de l'analyser, et un
chat au fond du jardin n'y fait plus qu'une dizaine de pixels. Quand ce qui
bouge est petit et que rien de ce que l'IA a reconnu ne le recouvre (une
voiture garée ailleurs ne compte pas), RustNVR
découpe un carré autour du mouvement dans le flux principal, en pleine
définition, et le fait analyser à son tour ; ce qui y est trouvé est placé
sur l'image entière, avec son cadre. Cela coûte une analyse de plus, dans
ce cas seulement. Un grand mouvement (quelqu'un près de la caméra) n'est
pas concerné. Le zoom ne regarde que là où la détection voit bouger : un
animal assis qui bouge à peine ne déclenche pas la détection ; pour un
animal loin de la caméra, une sensibilité élevée ou une zone dessinée
autour de l'endroit où il passe aide.

**Garder les images analysées**, puis **Rejouer l'IA** : RustNVR garde chaque
image analysée avec ce qu'il y a trouvé, et peut rejouer une journée avec
d'autres réglages (« Avant : rien · Maintenant : Personne 78 % »). C'est la
bonne façon de choisir un modèle ou un seuil sur vos propres images. Une
image se supprime seule depuis la page **Images** *(depuis la 2026.11.11)*,
une journée entière depuis « Rejouer l'IA ».
*(Depuis la 2026.12.02)* **Beaucoup d'images d'un coup** : page Images,
« Supprimer des images… » (administrateur) ouvre une fenêtre avec la
caméra, la période (dont « plus vieux que 7 / 30 jours »), le type et les
objets, et affiche combien d'images partiront et la place qu'elles
libèrent. Le type **« Sans détection IA »**, choisi d'office, efface les
images où l'IA n'a rien retenu (ombres, pluie, feuillage) ; « Avec un objet
reconnu » et « Toutes » prennent le reste. Deux clics sur « Supprimer » ;
les événements et les vidéos restent.
*(Depuis la 2026.12.01)* Avec **Lire les plaques**, le rejeu lit aussi la
plaque des véhicules (« Voiture 64 % (AB123CD) »). Il la lit sur l'image
gardée, celle du flux secondaire, plus petite : il en lit moins qu'en direct.
*(Depuis la 2026.12.01)* Le rejeu applique le seuil de confiance de
l'image elle-même : jour ou nuit selon son heure, et selon la vision de nuit
de la caméra à ce moment-là si votre seuil de nuit la suit.

### Lire les plaques d'immatriculation *(depuis la 2026.11.11)*

Paramètres → **Intelligence artificielle** → cochez **Lire les plaques
d'immatriculation**, puis téléchargez les deux petits modèles proposés
(13 Mo en tout, licence MIT) et enregistrez. Ça marche avec l'IA intégrée
comme avec CodeProject.AI.

Quand une voiture, un camion, un bus ou une moto est reconnu, RustNVR prend
une image du **flux principal** et lit la plaque. Elle s'affiche dans
l'événement (« Voiture 92 % · AB-123-CD »), part dans MQTT et dans les
notifications (variable `{plaque}`), et se cherche dans **Événements** →
**Plaque** (un morceau suffit : `AB-12`).

Il faut une plaque d'au moins **60 pixels de large** dans l'image : une
caméra qui filme l'entrée ou l'allée d'assez près. Une plaque n'est gardée
que si chaque caractère est lu avec une grande confiance : mieux vaut rien
qu'une plaque fausse. Les plaques restent sur votre serveur, et
disparaissent avec les événements.

**Plaques connues** : sous « Lire les plaques », « Ajouter une plaque »
associe une plaque à un nom (« Voiture de Paul »). Quand elle est lue, le
nom s'affiche avec elle : « AB-123-CD (Paul) » dans l'événement, dans les
notifications (`{plaque}`) et dans MQTT (`plate_owner`).

Si le fournisseur ne répond pas, l'événement est enregistré quand même, sans
objets. Détails, mesures et carte graphique :
[docs/AI.md](https://github.com/Guiyomee/RustNVR/blob/main/docs/AI.md).

## Assistant IA (MCP) *(depuis la 2026.12.02)*

Rien à voir avec la reconnaissance d'objets : le **serveur MCP** permet à un
assistant IA (Claude Desktop, Claude Code, Home Assistant, n8n…) de
consulter RustNVR, et selon le niveau choisi, de le piloter. Désactivé par
défaut ; il demande des comptes (Paramètres → Utilisateurs).

**Activer** : Paramètres → Intelligence artificielle → onglet **MCP**,
interrupteur « Serveur MCP », puis le **niveau maximal** :

- **Lecture** : caméras, événements, enregistrements, stockage, images ;
  l'assistant ne modifie rien ;
- **Action** : en plus, mettre en pause la détection ou une caméra, positions
  PTZ, signets, protection d'une période, export d'un extrait, time-lapse,
  événement manuel ;
- **Administration** : en plus, journaux, réglages de détection et d'IA,
  redémarrage d'une caméra, suppression d'événements (toujours avec un aperçu
  d'abord).

Chaque outil peut aussi être décoché un par un. Un assistant n'a jamais plus
que le compte de son jeton : un lecteur, ou un jeton en lecture seule, ne
fait que lire, et seulement ses caméras. Comptes, mots de passe, jetons,
sauvegardes, mises à jour, ajout ou suppression de caméras et de stockages
ne sont **jamais** proposés. Les actions sont notées au journal d'activité
et listées sous « Dernières actions ».

**Connecter un assistant** : créez un [jeton d'API](FR-Comptes-et-securite)
(lecture seule conseillée). L'onglet MCP donne l'adresse et les commandes
prêtes à copier, par exemple pour Claude Code :

```sh
claude mcp add --transport http rustnvr https://nvr.local:8080/api/v1/mcp \
  --header "Authorization: Bearer rnvr_…"
```

Claude Desktop passe par la commande `rustnvr mcp`, qui relaie vers le
serveur ; le jeton est lu dans une variable d'environnement :

```json
{ "mcpServers": { "rustnvr": {
    "command": "rustnvr",
    "args": ["mcp", "--url", "https://nvr.local:8080"],
    "env": { "RUSTNVR_TOKEN": "rnvr_…" } } } }
```

Prévu pour le réseau local ou un VPN : ne l'ouvrez jamais sur Internet (pas
de connecteur distant claude.ai). Les images envoyées à l'assistant sont
réduites à « Taille des images » (1280 px par défaut) ; les vidéos n'y
passent jamais, l'export donne un lien de téléchargement.
