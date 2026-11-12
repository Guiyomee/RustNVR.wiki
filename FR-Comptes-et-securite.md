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
- Les scripts peuvent utiliser l'authentification HTTP Basic d'un compte.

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
- Le journal ne montre jamais un mot de passe, ni une adresse de caméra
  complète (`rtsp://hôte:port` seulement), ni l'adresse d'un webhook.
- L'API ne renvoie jamais les chemins RTSP ni les identifiants des caméras.

**N'exposez pas RustNVR sur Internet sans HTTPS et sans mots de passe
solides** ; un VPN (WireGuard, Tailscale) reste le plus sûr.
