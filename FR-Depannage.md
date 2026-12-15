# Dépannage

[English](EN-Troubleshooting)

## Les journaux

| Installation | Commande |
|---|---|
| Docker | `docker compose logs -f` |
| Service, LXC | `journalctl -u rustnvr -f` |
| Interface | **Paramètres → Journaux** (administrateurs), en direct |
| Consommation | **Paramètres → Statistiques** *(depuis la 2026.11.12)* : processeur, mémoire, puce graphique et débit sur 1 h, 24 h ou 7 jours, pour RustNVR et chaque caméra, avec les pics et leur heure |

Plus de détails : `RUST_LOG=debug`.

## Une caméra reste « hors ligne »

- **Tester la connexion** dans sa fiche donne la raison : `401` (identifiant
  ou mot de passe), `404` (chemin RTSP inconnu de la caméra), délai dépassé
  (adresse, réseau).
- **Erreur 500 au SETUP** : la caméra n'accepte plus de connexion. Arrêtez
  l'autre logiciel qui la lit (Frigate, un second RustNVR, l'appli du
  fabricant), ou donnez-lui la [republication RTSP](FR-Cameras#republication-rtsp)
  de RustNVR.
- Sous Docker en réseau « bridge », vérifiez que le conteneur joint la
  caméra ; le réseau de l'hôte (par défaut) évite le problème.
- `rtsps://` (RTSP chiffré) n'est pas pris en charge : utilisez `rtsp://`.

## Le direct ne s'affiche pas

- Reste sur « Connexion au direct… » derrière un reverse proxy : cochez
  **Websockets Support** (Nginx Proxy Manager).
- **Caméra H.265** : beaucoup de navigateurs ne la décodent pas ; RustNVR
  convertit en H.264 si FFmpeg est là (quelques secondes d'attente en
  relecture). Une carte graphique transmise accélère la conversion.
- « Faible latence » (WebRTC) échoue : il faut un chemin UDP direct (réseau
  local ou VPN) ; le direct standard marche toujours.
- **iPhone** : le direct demande iOS 17.1 ou plus (depuis la 2026.12.02 ;
  avant, pas de direct sur iPhone). Pas encore essayé dans l'app Home Assistant.

## Derrière un reverse proxy

- « Refusé avant d'arriver à RustNVR » (avant la 2026.12.01 : « Erreur
  HTTP 403 ») sur une suppression ou une modification : un middleware de
  sécurité du proxy bloque les méthodes PUT, PATCH ou DELETE (CrowdSec
  AppSec, Coraza ou ModSecurity avec les règles OWASP, qui n'autorisent que
  GET, HEAD, POST et OPTIONS par défaut). Ajoutez `PUT PATCH DELETE` aux
  méthodes autorisées (`tx.allowed_methods` des règles OWASP), ou retirez ce
  middleware du routeur de RustNVR. L'accès direct par `http://IP:8080`
  confirme que le proxy est en cause.

## Le NAS

- « Stockage dégradé » : le partage n'est pas monté, en lecture seule, ou ne
  répond plus. L'enregistrement continue sur le disque local et reprend sur
  le NAS à son retour.
- Montez le partage dans le système (fstab ; option `soft` pour NFS), donnez
  le dossier au compte de RustNVR (Docker : `chown -R 1000:1000`), et cochez
  « Partage réseau monté obligatoire ».
- Le segment en cours d'écriture au moment de la panne est perdu.

## La détection

- Rien ne se déclenche : FFmpeg est-il installé (« non disponible » dans
  l'interface) ? La détection est-elle activée dans l'onglet Détection de la
  caméra, et pas en pause pour toutes les caméras ?
- Trop d'alertes (ombres, feuillage, pluie) : baissez la sensibilité,
  dessinez des zones, ajoutez l'IA avec « Personne » seulement, ou un seuil
  plus exigeant la nuit.
- Un objet qui s'arrête n'est plus détecté après ≈ 1 s : c'est le principe de
  la détection de mouvement.

## Mot de passe perdu

```sh
docker exec rustnvr rustnvr reset-password -c /config/config.toml
sudo runuser -u rustnvr -- rustnvr reset-password -c /etc/rustnvr/config.toml
pct exec <ctid> -- runuser -u rustnvr -- rustnvr reset-password -c /etc/rustnvr/config.toml
```

Un nouveau mot de passe pour `admin` est tiré au hasard et affiché ;
`--user nom` pour un autre compte. La double authentification du compte est
aussi retirée *(depuis la 2026.11.10)* : utile si le téléphone est perdu.

## Limites connues

- Son : AAC et G.711 seulement ; les autres (G.726, G.722…) sont enregistrés
  sans son.
- Images B : le segment est coupé (pas de réordonnancement).
- S3 et SFTP : envoi des segments terminés, sans relecture depuis le distant
  ni rétention côté distant.
- Le réseau (adresse, HTTPS) et les caméras de `config.toml` ne se règlent
  que dans `config.toml`.

Liste à jour : [README](https://github.com/Guiyomee/RustNVR#known-limits).
Toujours bloqué ? Ouvrez une [issue](https://github.com/Guiyomee/RustNVR/issues)
ou un fil dans le salon « aide » du [Discord](https://discord.gg/6aDKTM6pXY),
avec les lignes du journal (elles ne contiennent aucun mot de passe).
