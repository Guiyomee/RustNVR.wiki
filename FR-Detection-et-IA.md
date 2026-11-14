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
  ignorés par la détection et noircis sur les images (vignettes, captures,
  notifications). La vidéo enregistrée, jamais réencodée, reste entière.

Chaque mouvement devient un **événement** : vignette, page Événements,
timeline de la lecture, MQTT et [notifications](FR-Notifications). Un
événement se termine quelques secondes après la fin du mouvement.

*(Depuis la 2026.11.08)* La page Événements cherche jusqu'à 30 jours d'un
coup, par objet reconnu et par zone (après avoir choisi une caméra). Sur la
timeline, un événement avec un objet reconnu est marqué en vert et nommé ; sa
vignette s'affiche au survol.

Ombres, feuillage et pluie peuvent déclencher : baissez la sensibilité,
dessinez des zones, ou ajoutez l'IA pour ne garder que ce qui compte.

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

## Reconnaissance d'objets (IA, facultative)

Désactivée par défaut, et aucun modèle n'est fourni. L'IA n'analyse **que les
images des mouvements détectés** (5 au plus par événement), jamais le flux
en continu : elle dit ce qui bouge (personne, voiture, chien…).

**Paramètres → Intelligence artificielle**, deux fournisseurs :

| Fournisseur | Pour |
|---|---|
| **Intégrée** (YOLOX, exécuté par RustNVR) | rien d'autre à installer : bouton **Télécharger** (YOLOX-nano, 3,7 Mo, empreinte vérifiée), puis Enregistrer |
| **CodeProject.AI / DeepStack** | un serveur à part, utile surtout avec une carte NVIDIA |

Choisir un modèle intégré (un cœur de processeur de bureau) :

| Modèle | Temps par image | Résultat sur des images réelles |
|---|---|---|
| YOLOX-nano | ≈ 38 ms | personnes de jour ; manque des personnes de nuit |
| YOLOX-s | ≈ 410 ms | toutes les personnes, nuit comprise, sans fausse alerte : le meilleur compromis |
| YOLOX-m | ≈ 830 ms | plus sûr de lui, le plus gros raisonnable sans carte graphique |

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

**Garder les images analysées**, puis **Rejouer l'IA** : RustNVR garde chaque
image analysée avec ce qu'il y a trouvé, et peut rejouer une journée avec
d'autres réglages (« Avant : rien · Maintenant : Personne 78 % »). C'est la
bonne façon de choisir un modèle ou un seuil sur vos propres images.

Si le fournisseur ne répond pas, l'événement est enregistré quand même, sans
objets. Détails, mesures et carte graphique :
[docs/AI.md](https://github.com/Guiyomee/RustNVR/blob/main/docs/AI.md).
