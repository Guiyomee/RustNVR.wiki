# Debian / Ubuntu

[English](EN-Debian) · [Installation](FR-Installation)

RustNVR comme service systemd sur une machine Linux x86-64 (mini-PC, serveur
domestique) ou, depuis la 2026.11.11, ARM 64 bits (Raspberry Pi 4 et 5 sous
Raspberry Pi OS 64 bits). Vérifié de l'installation à la désinstallation sur
Ubuntu 26.04, et en mise à jour sur un Raspberry Pi 4 (Raspberry Pi OS 13) ;
l'archive est compilée sur Debian 12 et marche sur Debian 12 et 13 (et les
distributions aussi récentes). `install.sh` prend tout seul l'archive de la
machine (`linux-x86_64` ou `linux-aarch64`).

Sur Raspberry Pi : mettez les enregistrements sur un disque USB ou un NAS
plutôt que sur la carte SD (Paramètres → Stockage), et choisissez un petit
modèle de reconnaissance d'objets (YOLOX-nano ou YOLOX-s) : les gros prennent
plusieurs secondes par image.

## Installation rapide (archive précompilée)

Rien à compiler, ni Rust ni Node.js :

```sh
sudo apt install curl ffmpeg
curl -fsSLO https://raw.githubusercontent.com/Guiyomee/RustNVR/main/packaging/install.sh
sudo bash install.sh
```

`install.sh` télécharge la dernière version, vérifie son empreinte, puis crée
le compte `rustnvr`, les dossiers `/etc/rustnvr` et `/var/lib/rustnvr`, une
configuration de départ (HTTPS, compte `admin`, mot de passe tiré au hasard
et affiché une fois, gardé dans `/etc/rustnvr/rustnvr.env`) et démarre le
service. À la fin, il vérifie que l'interface répond et affiche sinon les
dernières lignes du journal.

Options : `--version v2026.12.02`, `--port 8081`, `--no-start`. Un port sous
1024 (80, 443) marche aussi : le service a ce seul droit
(`CAP_NET_BIND_SERVICE`).

**Mettre à jour** : `sudo rustnvr-update`. Seuls le programme et l'interface
sont remplacés. Depuis l'interface aussi *(depuis la 2026.11.10)* : **À propos → Mises à
jour → Mettre à jour vers …** (administrateurs). Un service séparé, en root,
télécharge la version sur le dépôt choisi à l'installation, vérifie son
empreinte, l'installe et redémarre RustNVR (une minute environ) ; la page se
recharge toute seule. Ce service est installé par une mise à jour à la main
faite avec le `rustnvr-update` de la 2026.11.10 ou plus récent. Si le bouton
n'apparaît pas (mise à jour faite depuis une version plus ancienne),
réinstallez une fois la version en place, comme À propos l'indique :
`sudo rustnvr-update --version v<version installée>`.

*(Depuis la 2026.12.02)* `rustnvr-update` installe avec le script de la
version téléchargée : une correction de l'installation (droits du service,
périphériques) s'applique dès cette mise à jour. Pour arriver à cette
version, c'est encore l'ancien script qui installe : un second
`rustnvr-update` juste après applique ses corrections.

**Redémarrer, arrêter** *(depuis la 2026.12.01)* : **Paramètres →
Système → Redémarrer RustNVR / Arrêter RustNVR** (administrateurs).
RustNVR termine ses segments et s'arrête ; systemd le relance après un
redémarrage, et le laisse arrêté après un arrêt (`sudo systemctl start
rustnvr` pour le relancer).

## Installation à la main, depuis le code

**Prérequis** : Rust stable, `gcc`, Node.js 24 et npm (pour l'interface),
FFmpeg conseillé.

```sh
cargo build --release              # programme : target/release/rustnvr
cd web && npm ci && npm run build  # interface : web/dist
```

**Installer** :

```sh
sudo useradd --system --home-dir /var/lib/rustnvr --shell /usr/sbin/nologin rustnvr
sudo install -d -o rustnvr -g rustnvr -m 0750 /etc/rustnvr /var/lib/rustnvr /var/lib/rustnvr/recordings
sudo install -m 0755 target/release/rustnvr /usr/local/bin/rustnvr
sudo install -d /usr/local/share/rustnvr
sudo cp -r web/dist /usr/local/share/rustnvr/web
```

**Configurer** : partez de [config.example.toml](https://github.com/Guiyomee/RustNVR/blob/main/config.example.toml),
copié en `/etc/rustnvr/config.toml` (propriétaire `rustnvr`, mode `0640`) :

```toml
[storage]
recordings_dir = "/var/lib/rustnvr/recordings"

[web]
listen = "0.0.0.0:8080"
static_dir = "/usr/local/share/rustnvr/web"
username = "admin"                     # premier compte administrateur
password_env = "RUSTNVR_WEB_PASSWORD"
tls_self_signed = true

[[cameras]]
id = "entree"
name = "Porte d'entrée"
main = { url = "rtsp://192.168.1.20:554/Streaming/Channels/101", username = "admin", password_env = "RUSTNVR_ENTREE_PASSWORD" }
sub = { url = "rtsp://192.168.1.20:554/Streaming/Channels/102", username = "admin", password_env = "RUSTNVR_ENTREE_PASSWORD" }
```

Les caméras peuvent aussi être ajoutées plus tard depuis l'interface. Les
mots de passe restent hors de `config.toml`, dans un fichier lisible par
root seulement, lu par systemd :

```sh
sudo install -m 0600 /dev/null /etc/rustnvr/rustnvr.env
sudoedit /etc/rustnvr/rustnvr.env
```

```sh
RUSTNVR_WEB_PASSWORD=un-mot-de-passe-long
RUSTNVR_ENTREE_PASSWORD=mot-de-passe-de-la-camera
```

Vérifiez la configuration :

```sh
sudo sh -c 'set -a; . /etc/rustnvr/rustnvr.env; /usr/local/bin/rustnvr check-config -c /etc/rustnvr/config.toml'
```

**Démarrer le service** ([rustnvr.service](https://github.com/Guiyomee/RustNVR/blob/main/packaging/systemd/rustnvr.service)) :

```sh
sudo install -m 0644 packaging/systemd/rustnvr.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now rustnvr
journalctl -u rustnvr -f
```

Le service tourne sous le compte `rustnvr`, ne peut écrire que dans
`/etc/rustnvr` et `/var/lib/rustnvr`, et redémarre en cas d'erreur. À
l'arrêt, les segments en cours sont terminés : aucun fichier partiel ne
reste. Les réglages faits dans l'interface sont écrits à côté de
`config.toml` (`*.ui.toml`, en `0600` quand ils contiennent des mots de
passe). Une fois un compte créé, `password_env` ne sert plus.

**Mettre à jour depuis le code** :

```sh
cargo build --release && (cd web && npm ci && npm run build)
sudo systemctl stop rustnvr
sudo install -m 0755 target/release/rustnvr /usr/local/bin/rustnvr
sudo rm -rf /usr/local/share/rustnvr/web && sudo cp -r web/dist /usr/local/share/rustnvr/web
sudo systemctl start rustnvr
```

## HTTPS

- `web.tls_self_signed = true` : RustNVR génère un certificat et journalise
  son empreinte (`journalctl -u rustnvr | grep fingerprint`) ; comparez-la
  avec celle du navigateur avant d'accepter.
- Ou votre certificat : `web.tls_cert` et `web.tls_key` (PEM lisibles par le
  compte `rustnvr`).
- Ou un reverse proxy : voir [Comptes et sécurité](FR-Comptes-et-securite).

## Pare-feu

| Flux | Port | Pour |
|---|---|---|
| TCP entrant | `web.listen` (8080) | interface, API, direct standard |
| UDP entrant | 32768–60999 | direct « Faible latence » (WebRTC), un port par spectateur |
| TCP entrant | 8554 | republication RTSP, si activée |
| TCP sortant | 554 (RTSP) des caméras | réception des flux |
| TCP sortant | 1883 / 8883 | MQTT, si utilisé |

Avec ufw, en limitant au réseau local :

```sh
sudo ufw allow from 192.168.1.0/24 to any port 8080 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 32768:60999 proto udp   # WebRTC seulement
```

## NAS, second disque, S3, SFTP

- **NAS ou second disque** : montez le partage (`/etc/fstab`, option `soft`
  pour NFS afin qu'une panne du NAS renvoie des erreurs au lieu de bloquer),
  donnez-en l'accès au compte `rustnvr` (options `uid=`/`gid=` d'un partage
  SMB, ou propriétaire du dossier), puis déclarez-le dans Paramètres →
  Stockage avec « Partage réseau monté obligatoire ».
- **S3, SFTP** : Paramètres → Stockage. Une clé privée SFTP va de préférence
  dans `/etc/rustnvr` (propriétaire `rustnvr`, mode `0600`).

## Sauvegarder

`/etc/rustnvr` (configuration et réglages, **dont des mots de passe**) et
`/var/lib/rustnvr/recordings/.rustnvr` (comptes, événements, vignettes,
réglages de détection, certificat). Copiez la base service arrêté, ou avec
`sqlite3 rustnvr.db ".backup /chemin/sauvegarde.db"`. La sauvegarde chiffrée
de l'interface (Paramètres → Sauvegarde) couvre la configuration. Les vidéos
sont des MP4 ordinaires.

## Désinstaller

```sh
sudo systemctl disable --now rustnvr rustnvr-update.path
sudo rm -f /etc/systemd/system/rustnvr.service /etc/systemd/system/rustnvr-update.*
sudo systemctl daemon-reload
sudo rm -rf /usr/local/bin/rustnvr /usr/local/bin/rustnvr-update /usr/local/share/rustnvr
sudo rm -f /usr/bin/rustnvr /usr/bin/rustnvr-update
sudo rm -rf /etc/rustnvr /var/lib/rustnvr /var/lib/rustnvr-update   # supprime aussi les enregistrements
sudo userdel rustnvr
```
