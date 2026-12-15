# Comptes et sécurité

[English](EN-Accounts-and-security)

## Comptes

**Paramètres → Utilisateurs** (administrateurs) :

| Rôle | Peut |
|---|---|
| **Administrateur** | tout : caméras, stockage, réglages, comptes |
| **Lecteur** | regarder : direct, enregistrements, événements, images, exports ; rien modifier |

- Mots de passe de 8 caractères au moins, chiffrés (Argon2) ; sessions de
  30 jours par cookie ; changer un mot de passe ferme les autres sessions.
- Cinq essais manqués bloquent une adresse 15 minutes (20 pour un compte,
  toutes adresses confondues).
- Chacun change son mot de passe depuis le menu de son profil.
- Les scripts peuvent utiliser l'authentification HTTP Basic d'un compte, ou
  mieux un jeton d'API (ci-dessous).

Un lecteur **n'a ni les pages Caméras et Stockage, ni les réglages** : ses
Paramètres se limitent à l'apparence (thème, langue) et à son mot de passe,
et le serveur lui refuse aussi la lecture des réglages. *(Depuis la
2026.11.07.)*

### Droits par caméra *(depuis la 2026.11.07)*

Un lecteur peut être limité à certaines caméras : Paramètres → Utilisateurs →
le bouton **Toutes les caméras** de son compte → « Seulement celles cochées ».
Les autres caméras **n'existent pas** pour lui : ni direct, ni
enregistrements, ni événements, ni images, ni exports. Le changement
s'applique tout de suite, sans reconnexion ; un direct déjà ouvert sur une
caméra retirée se ferme en quelques secondes.

### Double authentification *(depuis la 2026.11.10)*

En plus du mot de passe, un code à 6 chiffres donné par une application
d'authentification sur le téléphone (Google Authenticator, Aegis, 2FAS…).
Chacun l'active pour son propre compte : **Paramètres → Utilisateurs →
Activer la double authentification**, scanner le QR code, puis taper le premier
code affiché par l'application.

- **10 codes de secours** s'affichent alors **une seule fois** : gardez-les en
  lieu sûr. Chacun remplace une fois le code de l'application, si le
  téléphone est perdu ou changé.
- À la connexion, RustNVR demande le code après le mot de passe.
- Un administrateur peut retirer la double authentification d'un compte
  (bouton du compte dans Paramètres → Utilisateurs), pour quelqu'un qui a
  perdu son téléphone et ses codes. Si c'est le seul administrateur,
  `reset-password` la retire aussi (voir [Dépannage](FR-Depannage)).
- Avec la double authentification, HTTP Basic avec le mot de passe ne marche
  plus pour ce compte : les scripts passent par un jeton (ci-dessous).

### Jetons d'API *(depuis la 2026.11.10)*

Pour un script, une tablette ou Home Assistant, sans donner son mot de passe :
**Paramètres → Utilisateurs → Jetons d'API**, un nom (« Tablette du salon »),
puis **Créer**. Le jeton (`rnvr_…`) ne s'affiche qu'une fois : copiez-le.

- Il s'utilise avec l'en-tête `Authorization: Bearer rnvr_…`, ou comme mot
  de passe en HTTP Basic, avec le nom du compte.
- **Lecture seule** (coché par défaut) : il regarde, sans rien pouvoir
  modifier, même sur un compte administrateur.
- Un jeton ne peut ni gérer les comptes, ni changer de mot de passe, ni créer
  d'autres jetons.
- La liste montre la dernière utilisation de chaque jeton ; **Révoquer** le
  coupe tout de suite.

### Activité des comptes *(depuis la 2026.11.07)*

**Paramètres → Activité des comptes** (administrateurs) : qui s'est connecté,
depuis quelle adresse, les connexions refusées, et qui a modifié quoi
(réglages, caméras, comptes, exports), avec l'heure et le résultat. Les
simples consultations ne sont pas notées. Gardé 180 jours.

## HTTPS

Activé par défaut par Docker et par les scripts d'installation, avec un
certificat **auto-signé** créé pour l'adresse de la machine. Le navigateur
avertit une fois : comparez l'empreinte qu'il montre avec celle du journal
(« HTTPS enabled … sha256= »). D'autres noms (adresse VPN, nom DNS) :
`tls_names` dans `config.toml`. Un vrai certificat : `tls_cert` et `tls_key`,
ou un reverse proxy.

## Derrière un reverse proxy (Nginx Proxy Manager, Caddy…)

Pour un nom de domaine et un certificat Let's Encrypt :

| Nginx Proxy Manager | Valeur |
|---|---|
| Scheme | `https` (le certificat auto-signé de RustNVR est accepté) |
| Forward Hostname / IP, Port | l'adresse de RustNVR, `8080` |
| **Websockets Support** | **coché** : le direct et l'état en temps réel en ont besoin |
| SSL | Let's Encrypt, Force SSL |

Puis **déclarez le proxy à RustNVR**, sinon les cinq essais manqués de
n'importe qui bloqueraient tout le monde derrière le proxy. Dans
`config.toml`, section `[web]`, puis redémarrez :

```toml
trusted_proxies = ["192.168.1.5"]
```

Le direct « Faible latence » (WebRTC) ne passe pas par un proxy : il lui faut
un chemin UDP direct (réseau local ou VPN).

## Les secrets

- Les mots de passe des caméras, du MQTT et du stockage sont dans les
  fichiers `*.ui.toml` à côté de `config.toml`, lisibles par leur seul
  propriétaire ; ils peuvent aussi venir de variables d'environnement
  (`password_env`).
- *(Depuis la 2026.12.02)* **Les chiffrer sur le disque** : donnez une clé
  à RustNVR par la variable d'environnement `RUSTNVR_SECRET_KEY` (16
  caractères au moins, par exemple `openssl rand -base64 24`), ou par un
  fichier nommé dans `RUSTNVR_SECRET_KEY_FILE` (un secret Docker). Les mots
  de passe, jetons et phrases secrètes des `*.ui.toml` sont alors écrits
  chiffrés (`enc:v1:…`), ceux déjà là au démarrage suivant ; `config.toml`,
  que vous écrivez vous-même, n'est pas touché. Une copie du dossier de
  configuration ne contient plus de mot de passe en clair. **Gardez la clé
  ailleurs** (le fichier `.env` de Docker, `/etc/rustnvr/rustnvr.env`) : sans
  elle, RustNVR refuse de démarrer et il faut ressaisir les mots de passe.
  Les sauvegardes (Paramètres → Sauvegarde) les gardent en clair dans leur
  propre chiffrement : elles se restaurent avec ou sans clé.
- Le journal ne montre jamais un mot de passe, ni une adresse de caméra
  complète (`rtsp://hôte:port` seulement), ni l'adresse d'un webhook.
- L'API ne renvoie jamais les chemins RTSP ni les identifiants des caméras.

**N'exposez pas RustNVR sur Internet sans HTTPS et sans mots de passe
solides** ; un VPN (WireGuard, Tailscale) reste le plus sûr.
