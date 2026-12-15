# Proxmox VE

[English](EN-Proxmox) · [Installation](FR-Installation)

## Conteneur LXC (le plus léger)

Depuis le shell de l'**hôte** Proxmox, en root :

```sh
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Guiyomee/RustNVR/main/packaging/proxmox/rustnvr-lxc.sh)"
```

Le script crée un conteneur Debian (13, sinon 12) avec démarrage
automatique, y installe FFmpeg et la dernière version de RustNVR, puis
affiche l'adresse, le compte et le mot de passe.

### Le menu

Lancé dans un terminal sans option, le script propose :

- **Paramètres par défaut** : conteneur non privilégié, 2 cœurs, 2 Go, 8 Go
  de disque, DHCP ; un résumé à confirmer avant la création ;
- **Paramètres avancés** : tous les réglages des Proxmox VE Helper-Scripts,
  un écran par réglage, « Retour » revient à l'écran précédent : type, mot de
  passe root, numéro, nom, disque, cœurs, mémoire, swap, stockages, Debian 12
  ou 13, pont ou vnet SDN, IPv4 (DHCP ou fixe), IPv6, MTU, DNS, adresse MAC,
  VLAN, étiquettes, SSH, fonctions (nesting, keyctl, FUSE, TUN…), carte
  graphique, montages, cache apt, proxy, fuseau horaire, protection ; puis
  ceux de RustNVR : port, mot de passe admin, version, **lieu des
  enregistrements** (disque du conteneur, dossier de l'hôte ou **partage
  SMB**). Le résumé final permet encore de revenir en arrière ; les réglages
  peuvent ensuite être enregistrés ;
- **Réglages enregistrés pour RustNVR** et **Mes réglages par défaut** (ceux
  des Helper-Scripts) quand ces fichiers existent
  (`/usr/local/community-scripts/defaults/rustnvr.vars`,
  `/usr/local/community-scripts/default.vars`). Le numéro, les adresses
  fixes, l'adresse MAC et les mots de passe n'y sont jamais écrits.

Sans mot de passe root, root est connecté automatiquement à la console web
de Proxmox et à `pct console`.

### Sans menu

Avec des options, rien n'est demandé. Avec la commande d'une ligne, elles se
placent après `--`. Les réglages peuvent aussi venir de l'environnement, sous
les noms des Helper-Scripts (`var_cpu`, `var_ram`, `var_disk`, `var_brg`…) :

```sh
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Guiyomee/RustNVR/main/packaging/proxmox/rustnvr-lxc.sh)" -- --help
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Guiyomee/RustNVR/main/packaging/proxmox/rustnvr-lxc.sh)" -- --ctid 120 --ip 192.168.1.50/24 --gw 192.168.1.1 --gpu
var_cpu=4 var_ram=4096 bash -c "$(curl -fsSL https://raw.githubusercontent.com/Guiyomee/RustNVR/main/packaging/proxmox/rustnvr-lxc.sh)" -- -y
```

| Option | Défaut | |
|---|---|---|
| `--ctid N`, `--hostname NOM` | le prochain libre, `rustnvr` | |
| `--cores`, `--memory`, `--swap`, `--disk` | 2, 2048 Mo, 512 Mo, 8 Go | 2 Go laissent de la place à la reconnaissance d'objets |
| `--storage ID`, `--template-storage ID` | le premier stockage actif, `local` | disque du conteneur, modèle Debian |
| `--debian 12\|13`, `--privileged` | 13, non privilégié | privilégié : déconseillé, inutile à RustNVR |
| `--root-password P`, `--ssh-key FICHIER`, `--ssh` | aucun | accès root ; `--ssh` installe le serveur SSH |
| `--bridge`, `--ip`, `--gw` | `vmbr0`, `dhcp` | `--ip 192.168.1.50/24 --gw 192.168.1.1` |
| `--ipv6 none\|auto\|dhcp\|ADR/MASQUE`, `--gw6` | `none` | |
| `--mtu`, `--mac`, `--vlan`, `--dns "IP IP"`, `--searchdomain` | ceux de Proxmox et de l'hôte | |
| `--tags`, `--timezone`, `--protection`, `--console tty\|console\|shell` | `rustnvr`, celui de l'hôte, non, `tty` | le fuseau sert aux heures de nuit de l'IA |
| `--no-nesting`, `--keyctl`, `--fuse`, `--tun`, `--mknod`, `--mount-fs nfs,cifs` | nesting seul | RustNVR n'a besoin que de nesting |
| `--apt-cacher IP`, `--proxy URL`, `--no-proxy LISTE`, `--host-ca` | — | téléchargements de l'installation |
| `--post-install FICHIER`, `--verbose` | — | script de l'hôte lancé à la fin |
| `--port N`, `--password P`, `--version vX` | 8080, tiré au hasard, la dernière | `--password` : le compte admin de RustNVR |
| `--gpu`, `--gpu-device PATH` | — | carte graphique pour les conversions H.264 |
| `--recordings DIR` | — | dossier de l'hôte pour les enregistrements |
| `--smb '\\IP\partage\dossier'`, `--smb-user`, `--smb-domain` | — | partage SMB pour les enregistrements |
| `--archive FICHIER` | — | une archive de l'hôte (son `.sha256` à côté) au lieu du téléchargement |
| `-y` | — | aucun menu, même dans un terminal |

**Mots de passe** : passés en option, ils restent dans l'historique du shell
et se voient dans la liste des processus pendant l'installation. Le menu les
demande sans les afficher ; sans menu, préférez l'environnement :
`RUSTNVR_ROOT_PASSWORD`, `RUSTNVR_WEB_PASSWORD`, `RUSTNVR_SMB_PASSWORD`.

**Mettre à jour**, depuis l'hôte : `pct exec <ctid> -- /usr/local/bin/rustnvr-update`. Depuis l'interface aussi *(depuis la 2026.11.10)* : **À propos → Mises à
jour → Mettre à jour vers …** (administrateurs). Un service séparé, en root,
télécharge la version sur le dépôt choisi à l'installation, vérifie son
empreinte, l'installe et redémarre RustNVR (une minute environ) ; la page se
recharge toute seule. Ce service est installé par une mise à jour à la main
faite avec le `rustnvr-update` de la 2026.11.10 ou plus récent. Si le bouton
n'apparaît pas (mise à jour faite depuis une version plus ancienne),
réinstallez une fois la version en place, depuis l'hôte :
`pct exec <ctid> -- /usr/local/bin/rustnvr-update --version v<version installée>`.

*(Depuis la 2026.12.02)* `rustnvr-update` installe avec le script de la
version téléchargée : une correction de l'installation (droits du service,
périphériques) s'applique dès cette mise à jour. Pour arriver à cette
version, c'est encore l'ancien script qui installe : un second
`rustnvr-update` juste après applique ses corrections.

## Où vont les enregistrements

**Disque du conteneur** (par défaut, `--disk`).

**Dossier de l'hôte** : `--recordings /chemin/sur/l-hôte` l'ajoute comme point
de montage `mp0` sur `/var/lib/rustnvr/recordings`. Dans un conteneur non
privilégié, le compte N du conteneur est le compte 100000 + N de l'hôte : le
script donne le dossier au compte `rustnvr` du conteneur (en général
`100999:100999`). Sur un partage où root de l'hôte ne peut pas changer le
propriétaire (NFS en `root_squash`, CIFS), le script prévient et continue :
réglez alors le propriétaire côté serveur ou dans les options de montage. La
base et les vignettes restent sur le disque du conteneur.

**Partage SMB** (`--smb`, ou le menu). Un conteneur non privilégié ne peut
pas monter un partage lui-même : le script le monte **sur l'hôte**. Il
essaie d'abord le partage avant de créer quoi que ce soit, puis :

- écrit les identifiants dans `/etc/rustnvr-lxc/smb-<ctid>.cred` (root
  seulement) ;
- ajoute une ligne à `/etc/fstab` : `/mnt/rustnvr-<ctid>`, au compte
  `rustnvr` du conteneur, `soft,nofail` ;
- rend `/mnt/rustnvr-<ctid>` non modifiable tant que le partage n'y est pas
  monté : RustNVR ne remplit jamais le disque de l'hôte à sa place ;
- donne le partage au conteneur sur `/nas` et le déclare dans RustNVR comme
  destination par défaut, « partage réseau monté obligatoire » : sans le
  partage, l'enregistrement continue sur le disque du conteneur ;
- active `rustnvr-smb@<ctid>.timer` : toutes les 2 minutes, il remonte le
  partage s'il manque (un NAS qui démarre après Proxmox), puis redémarre le
  conteneur pour qu'il le voie.

**NAS à la main** (conteneur déjà créé, ou NFS) : montez le partage sur
l'hôte (fstab), puis donnez-le avec `pct set <ctid> -mp1 /mnt/nas/rustnvr,mp=/nas` ;
déclarez `/nas` dans Paramètres → Stockage (« Partage réseau monté
obligatoire »). Le compte du partage côté hôte doit correspondre (option
`uid=100999,gid=100999` d'un montage CIFS ; `pct exec <ctid> -- id rustnvr`
donne le compte, à augmenter de 100000).

**Sauvegardes vzdump** : un point de montage pris sur un dossier de l'hôte
(`mp0`, `mp1`…) n'entre pas dans les sauvegardes du conteneur ; seul son
disque y est. Pour la configuration seule, RustNVR a sa propre sauvegarde
(Paramètres → Sauvegarde).

## Carte graphique (Intel Quick Sync, AMD)

`--gpu` installe les pilotes VAAPI et transmet `/dev/dri/renderD128` au
conteneur (option `dev0` de Proxmox VE 8.2 et plus, avec le groupe `render`
du conteneur). À la main, ou sur une version plus ancienne, dans
`/etc/pve/lxc/<ctid>.conf` :

```
dev0: /dev/dri/renderD128,gid=<gid du groupe render dans le conteneur>
```

Avant 8.2 : `lxc.cgroup2.devices.allow: c 226:128 rwm` et
`lxc.mount.entry: /dev/dri/renderD128 dev/dri/renderD128 none bind,optional,create=file`.
Puis Paramètres → Réseau → « Convertir sur la carte graphique » : l'état de
la carte s'affiche à côté. Une carte ajoutée après coup est prise en compte
au prochain `rustnvr-update`.

## Webcam USB

Transmettez-la au conteneur avec le groupe `video` (44 sous Debian), puis
relancez l'installation pour ouvrir `/dev` au service :

```sh
pct set <ctid> -dev1 /dev/video0,gid=44
pct reboot <ctid>
pct exec <ctid> -- /usr/local/bin/rustnvr-update
```

Puis Caméras → Ajouter → « Webcam USB ».

## Depuis votre propre Gitea ou Forgejo

`RUSTNVR_SOURCE` (ou `--source`) prend le script, `install.sh` et les
archives sur ce serveur plutôt que sur GitHub. Ses publications doivent
contenir l'archive et son `.sha256` :

```sh
RUSTNVR_SOURCE=https://gitea.example.org bash -c "$(curl -fsSL https://gitea.example.org/Guiyomee/RustNVR/raw/branch/main/packaging/proxmox/rustnvr-lxc.sh)"
```

`rustnvr-update` reprend ensuite ce serveur tout seul (`/var/lib/rustnvr-update/update.conf` depuis la 2026.12.02,
`/etc/rustnvr/update.conf` avant).

**Sans accès à GitHub** (machine hors ligne, version de développement) :
`--archive` installe une archive déjà présente sur l'hôte. Les mises à jour
se font de même : `pct push <ctid> <archive> /root/…` (et son `.sha256`),
puis `pct exec <ctid> -- /usr/local/bin/rustnvr-update --archive /root/…`.

## Machine virtuelle avec Docker

Pour ceux qui préfèrent une VM : une VM Debian avec Docker, puis l'image
publiée (voir [Docker](FR-Docker)). La carte graphique se transmet alors à la
VM (passage PCI de l'iGPU), puis au conteneur (`/dev/dri`, groupe `render`).
