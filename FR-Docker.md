# Docker

[English](EN-Docker) · [Installation](FR-Installation)

Image multi-étapes : interface web (Node 24), programme (Rust, avec la
reconnaissance d'objets intégrée), puis une Debian 13 minimale avec FFmpeg.
Le programme tourne sous un compte sans privilèges (uid 1000).
*(Depuis la 2026.12.02)* `compose.yaml` retire aussi au conteneur tous les
droits spéciaux de Linux (`cap_drop: ALL`) et l'empêche d'en gagner
(`security_opt: no-new-privileges:true`) : RustNVR n'en a pas besoin, et la
carte graphique ou une webcam passent par les groupes (`group_add`), pas par
ces droits. Le système de l'image y est aussi en lecture seule
(`read_only: true`, avec `/tmp` en mémoire par `tmpfs`) : RustNVR n'écrit que
dans `/config` et `/data`. Si vous écrivez votre propre fichier Compose,
reprenez ces réglages.

Deux façons de l'obtenir :

- **image publiée** `ghcr.io/guiyomee/rustnvr` (Linux x86-64 et, depuis la
  2026.11.11, ARM 64 bits : Docker prend celle de la machine), construite par
  GitHub à chaque mise à jour du dépôt : rien à compiler ;
- **construite sur votre machine** depuis le code (`build: .`), par exemple
  pour une version modifiée.

## 1. Image publiée (le plus simple)

```sh
mkdir rustnvr && cd rustnvr
curl -fsSLO https://raw.githubusercontent.com/Guiyomee/RustNVR/main/compose.yaml
echo 'RUSTNVR_WEB_PASSWORD=un-mot-de-passe-solide' > .env
chmod 600 .env
docker compose up -d
docker compose logs -f
```

Étiquettes : `latest` (dernière version du dépôt), `2026.12.02` (une version
publiée, qui ne change plus), `sha-…` (un commit précis).

**Portainer** : Stacks → Add stack → « Web editor », collez `compose.yaml`
et ajoutez la variable `RUSTNVR_WEB_PASSWORD`.

Interface : **`https://<machine-docker>:8080/`**, compte `admin` et le mot de
passe du `.env`.

## 2. Construire depuis le code

Récupérez le dépôt. **Ne copiez pas** `config.toml` ni les `*.ui.toml` d'une
installation : ils contiennent les mots de passe des caméras, du MQTT et du
stockage (`.gitignore` et `.dockerignore` les écartent). Dans
`compose.yaml`, remplacez la ligne `image: ghcr.io/…` par `build: .`, puis :

```sh
echo 'RUSTNVR_WEB_PASSWORD=un-mot-de-passe-solide' > .env
chmod 600 .env
docker compose up -d --build
```

La première construction compile tout le projet (plusieurs minutes,
quelques Go d'espace disque) ; les suivantes réutilisent le cache.

## 3. HTTPS

La configuration Docker active un certificat auto-signé, créé au premier
démarrage pour l'adresse de la machine. Le navigateur avertit une fois :
comparez l'empreinte qu'il montre avec celle du journal (« HTTPS enabled …
sha256= »), puis acceptez. Une adresse `http://…:8080` est redirigée vers
`https://`. Autres noms (adresse VPN, nom DNS) : `tls_names` dans
`/config/config.toml`. Un vrai certificat : un reverse proxy (voir
[Comptes et sécurité](FR-Comptes-et-securite#derrière-un-reverse-proxy-nginx-proxy-manager-caddy))
ou `tls_cert` / `tls_key`.

Installation antérieure sans HTTPS (`/config/config.toml` n'est créé qu'au
premier démarrage) : ajoutez la ligne une fois.

```sh
docker exec rustnvr sh -c "grep -q '^tls_self_signed' /config/config.toml || sed -i 's/^\[web\]$/[web]\ntls_self_signed = true/' /config/config.toml"
docker restart rustnvr
```

## 4. Réseau

`compose.yaml` utilise le réseau de l'hôte (`network_mode: host`) : RustNVR
joint les caméras comme l'hôte, la recherche ONVIF (multicast) et le direct
« Faible latence » (WebRTC, UDP) fonctionnent. En réseau « bridge » (retirez
`network_mode`, décommentez `ports`), le direct standard marche, pas le
WebRTC ni la recherche ONVIF automatique.

**Autre port.** En réseau de l'hôte, `ports` n'a aucun effet : RustNVR écoute
sur `listen` de `/config/config.toml` (8080). Pour un autre port, sans
toucher à ce fichier, ajoutez dans `environment` :

```yaml
      RUSTNVR_WEB_LISTEN: "0.0.0.0:8082"
```

Pratique pour faire tourner deux RustNVR sur la même machine. Le contrôle de
santé suit le même port.

**Republication RTSP** (Paramètres → Réseau) : port 8554 en TCP. En réseau
de l'hôte, rien à ajouter ; en « bridge », ajoutez `"8554:8554"` à `ports`.

Une caméra n'accepte souvent que quelques connexions RTSP : si une caméra
reste « hors ligne » (erreur 500 au SETUP), arrêtez l'autre logiciel qui la
lit, ou utilisez la [republication RTSP](FR-Cameras#republication-rtsp).

## 5. Réglages propres à votre machine

Ne modifiez pas `compose.yaml` : mettez vos lignes dans
`compose.override.yaml`, que `docker compose up -d` fusionne tout seul
(modèle : [compose.homelab.example.yaml](https://github.com/Guiyomee/RustNVR/blob/main/compose.homelab.example.yaml)).
Avec Portainer (stack depuis un dépôt Git), gardez `compose.yaml` comme
fichier principal et ajoutez le vôtre dans « Additional paths ».

**Disque ou NAS** monté sur l'hôte : ajoutez-le dans `volumes`, donnez le
dossier au compte 1000, puis déclarez `/nas` dans Paramètres → Stockage
(« Partage réseau monté obligatoire ») :

```yaml
services:
  rustnvr:
    volumes:
      - /mnt/nas/rustnvr:/nas
```

```sh
sudo chown -R 1000:1000 /mnt/nas/rustnvr
```

**Webcam USB** : le périphérique, avec le groupe `video` de l'hôte
(`getent group video`, souvent 44). Un chemin `/dev/v4l/by-id/…` ne change
pas quand la webcam est branchée ailleurs, mais il faut alors monter
`/dev/v4l:/dev/v4l:ro` aussi.

```yaml
services:
  rustnvr:
    devices:
      - /dev/video0:/dev/video0
    group_add:
      - "44"
```

**Carte graphique**, pour les conversions H.264 (direct, relecture et
exports pour les navigateurs sans H.265) et pour qu'elle apparaisse dans
Paramètres → Intelligence artificielle → Cartes graphiques :

- **Intel, AMD** (VAAPI) : le périphérique et le groupe propriétaire sur
  l'hôte (`stat -c '%g %G' /dev/dri/renderD128`). L'image contient les
  pilotes (Intel `iHD` et `i965`, AMD) ; sur un processeur Intel jusqu'à la
  9ᵉ génération, c'est `i965` qui encode le H.264.

  ```yaml
  services:
    rustnvr:
      devices:
        - /dev/dri:/dev/dri
      group_add:
        - "992"
  ```

- **NVIDIA** (NVENC), avec nvidia-container-toolkit sur l'hôte :

  ```yaml
  services:
    rustnvr:
      gpus: all
      environment:
        NVIDIA_DRIVER_CAPABILITIES: compute,video,utility
  ```

Dans une VM, la carte doit d'abord être transmise à la VM (passthrough).
Réglage : Paramètres → Réseau → « Convertir sur la carte graphique quand
c'est possible » (actif par défaut). Au démarrage, des essais choisissent ce
qui marche ; sans carte, ou si les essais échouent, le processeur convertit.

## 6. Données

| Volume | Contenu |
|---|---|
| `rustnvr-config` → `/config` | `config.toml` (créé au premier démarrage) et les réglages faits dans l'interface (`*.ui.toml`, mots de passe des caméras compris) |
| `rustnvr-data` → `/data` | enregistrements (`/data/recordings`), base, vignettes, copies H.264, exports (`/data/rustnvr`) |

Lire et remplacer `config.toml` :

```sh
docker compose exec rustnvr sh -c 'cat /config/config.toml'
docker compose cp ./config.toml rustnvr:/config/config.toml
docker compose restart
```

## 7. Reconnaissance d'objets

Paramètres → Intelligence artificielle → « Intégrée » → **Télécharger**, puis
« Enregistrer » : le modèle est récupéré par le conteneur (accès à Internet
nécessaire), vérifié et gardé dans `/data/rustnvr/models/`. Sans accès à
Internet, copiez-le, puis indiquez `/config/yolox_nano.onnx` comme fichier
du modèle :

```sh
docker compose cp yolox_nano.onnx rustnvr:/config/yolox_nano.onnx
```

**CodeProject.AI** peut tourner dans son propre conteneur (image
`codeproject/ai-server`, port 32168) : Paramètres → Intelligence
artificielle → « CodeProject.AI / DeepStack », bouton « Tester l'adresse ».
Sur un iGPU Intel, il calcule sur le processeur (≈ 1 s par image), plus lent
que la reconnaissance intégrée : il n'a d'intérêt qu'avec une carte NVIDIA
(image `cuda`). Voir [Détection et IA](FR-Detection-et-IA).

## 8. Mise à jour, arrêt, santé

```sh
docker compose pull && docker compose up -d   # image publiée
docker compose up -d --build                  # construite : après git pull
docker compose down                           # arrête (les volumes sont gardés)
```

`docker stop` envoie SIGTERM : RustNVR termine ses segments et s'arrête
proprement.

*(Depuis la 2026.12.01)* **Paramètres → Système → Redémarrer RustNVR**
(administrateurs) fait la même chose puis compte sur Docker pour relancer
le conteneur : il faut une politique `restart` (`unless-stopped` dans le
`compose.yaml` fourni). « Arrêter » n'est pas proposé sous Docker, qui le
relancerait aussitôt : `docker stop rustnvr`.

L'image a un **contrôle de santé** : toutes les 30 s, `rustnvr health`
interroge le serveur. Portainer et `docker ps` affichent « healthy », ou
« unhealthy » après 3 échecs (port déjà pris, configuration invalide,
serveur bloqué). Docker ne redémarre pas seul un conteneur « unhealthy » ;
`restart: unless-stopped` le relance s'il s'arrête.
