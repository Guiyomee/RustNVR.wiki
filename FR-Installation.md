# Installation

[English](EN-Installation)

RustNVR tourne sur Linux x86-64 et, depuis la 2026.11.11, sur ARM 64 bits
(Raspberry Pi 4 et 5 sous Raspberry Pi OS 64 bits, autres cartes ARM) avec
Docker ou Debian. Trois façons de l'installer :

| Installation | Pour qui | Guide |
|---|---|---|
| **Docker** | une machine qui a déjà Docker ou Portainer ; le plus simple | [Docker](FR-Docker) |
| **Proxmox VE** (conteneur LXC) | un serveur Proxmox : une commande crée tout | [Proxmox](FR-Proxmox) |
| **Debian / Ubuntu** (service systemd) | un mini-PC ou un serveur, sans Docker | [Debian / Ubuntu](FR-Debian) |

FFmpeg est conseillé (détection de mouvement, vignettes, conversions H.264) :
il est dans l'image Docker et installé par les scripts. Sans lui,
l'enregistrement, le direct et la relecture marchent ; les autres fonctions
sont signalées « non disponibles ».

Il faut des caméras RTSP en H.264 ou H.265, idéalement avec un **sous-flux**
de faible définition (le direct et la détection en sont bien plus légers).

## Premier accès

1. Ouvrez **`https://<serveur>:8080/`**. Le certificat est auto-signé : le
   navigateur avertit une fois. Comparez l'empreinte qu'il montre avec celle
   du journal (« HTTPS enabled … sha256= »), puis acceptez.
2. Connectez-vous avec le compte **`admin`** et le mot de passe donné à
   l'installation (Docker : celui du `.env` ; scripts : affiché à la fin).
3. **Caméras → Rechercher sur le réseau** trouve les caméras ONVIF et
   propose leurs adresses ; ou **Ajouter une caméra** avec son adresse RTSP.
   Voir [Caméras](FR-Cameras).
4. Choisissez où enregistrer dans **Paramètres → Stockage**
   ([Enregistrement et stockage](FR-Stockage)).

Les comptes se gèrent ensuite dans **Paramètres → Utilisateurs**
([Comptes et sécurité](FR-Comptes-et-securite)).

L'interface est en français et en anglais (**Paramètres → Général →
Langue**), et en danois depuis la 2026.12.02. Depuis la 2026.12.02, d'autres langues peuvent venir de fichiers
de traduction : ceux livrés avec RustNVR apparaissent dans la même liste,
sous le nom de leur langue et avec leur part traduite (un texte non traduit
reste en anglais). Tant qu'aucune langue n'est choisie, l'interface prend
celle du navigateur si elle existe, l'anglais sinon. Pour
essayer ou écrire une traduction, un fichier `lang/<code>.json` posé à côté
de `config.toml` (Docker : `/config/lang/da.json`) est lu au chargement de
la page ; il peut aussi changer quelques mots du français ou de l'anglais
(`lang/fr.json` avec seulement ces textes). La façon de traduire est expliquée dans
[web/src/locales](https://github.com/Guiyomee/RustNVR/tree/main/web/src/locales)
(en anglais). Les messages du serveur (erreurs, journal) et les noms des
entités Home Assistant restent en français.

## Mettre à jour

| Installation | Commande |
|---|---|
| Docker | `docker compose pull && docker compose up -d` (Portainer : « Update the stack » avec « Re-pull image ») |
| Proxmox | `pct exec <ctid> -- /usr/local/bin/rustnvr-update` |
| Debian / Ubuntu | `sudo rustnvr-update` |

La configuration, les réglages et les enregistrements sont gardés ; la base
de données est migrée au démarrage.

**Être prévenu des nouvelles versions** : rien à régler. RustNVR compare sa
version à la dernière publication du dépôt officiel, au démarrage puis
toutes les 12 heures, et affiche un bandeau avec les nouveautés et la
procédure. Rien ne s'installe tout seul. À propos → Mises à jour : un
interrupteur coupe la vérification. Pour surveiller un autre dépôt (votre
Gitea, un fork) : `[updates] repository = "https://gitea.exemple.org/proprietaire/RustNVR"`
dans `config.toml`.

## Mot de passe perdu

Un nouveau mot de passe pour `admin` (créé s'il n'existe plus, rendu
administrateur, ses sessions fermées), tiré au hasard et affiché ; RustNVR
peut rester en marche :

```sh
docker exec rustnvr rustnvr reset-password -c /config/config.toml                     # Docker
sudo runuser -u rustnvr -- rustnvr reset-password -c /etc/rustnvr/config.toml          # Debian / Ubuntu
pct exec <ctid> -- runuser -u rustnvr -- rustnvr reset-password -c /etc/rustnvr/config.toml  # Proxmox, depuis l'hôte
```

`--user nom` pour un autre compte, `--password-env VAR` pour choisir le mot de
passe (lu dans la variable `VAR`).
