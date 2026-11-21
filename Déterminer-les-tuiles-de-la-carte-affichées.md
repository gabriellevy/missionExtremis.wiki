# Carte du jeu : retrouver et éditer manuellement les images affichées

L'onglet Missions affiche une carte du monde fondée sur les tuiles [OpenStreetMap](https://www.openstreetmap.org) (schéma « XYZ », 256×256 pixels, projection Web Mercator), rendue par Leaflet.

> Documentation détaillée dans le dépôt : [docs/carte-tuiles.md](https://github.com/gabriellevy/missionExtremis/blob/main/docs/carte-tuiles.md)

## Où sont les images

- Fichiers locaux : `src/main/resources/static/carte/tuiles/{z}/{x}/{y}.png`
- Chargement : `home.html` (lignes ~424-429) — la page teste 4 tuiles sentinelles en HEAD ; si elles existent, elle utilise les couches locales (`carte/tuiles/{z}/{x}/{y}.png`), sinon elle se rabat sur `https://tile.openstreetmap.org/{z}/{x}/{y}.png`.

Chaque image affichée est une tuile PNG 256×256, indépendante et déterministe.

## Comment retrouver la tuile d'un point affiché

### Méthode 1 — depuis le navigateur (la plus directe)

Ouvrir les outils dev (F12) → onglet Réseau → filtrer sur « tuiles » → faire glisser/zoomer la carte. Chaque image chargée apparaît avec son URL exacte, ex. `carte/tuiles/12/2074/1409.png` → c'est littéralement le chemin du fichier dans les sources.

### Méthode 2 — calcul depuis des coordonnées
n = 2^zoom
x = floor((lon + 180) / 360 × n)
y = floor((1 − ln(tan(lat) + 1/cos(lat)) / π) / 2 × n)

- Coordonnées des lieux : `src/main/java/com/extremis/core/Lieu.java` (`latitude()` / `longitude()`).
- Fonctions `indice_x` / `indice_y` : `tools/telecharger-tuiles.py`.
- La zone de jeu couvre en détail les zooms jusqu'à 13 (ré-amplifiés jusqu'à 16 côté affichage).

## Éditer à la main

- Une tuile = un PNG indépendant : ouvrir dans GIMP/Krita/Photoshop et modifier en place, puis relancer le serveur (les fichiers `static` sont servis tels quels).
- Pour une zone entière : modifier tous les PNG couvrant cette zone (aux zooms intermédiaires, une même zone correspond à plusieurs fichiers).
- Régénération : `python3 tools/telecharger-tuiles.py` (idempotent).

## Attribution

Conserver l'attribution « © OpenStreetMap » (couche Leaflet `attribution`) même après retouche, conformément à la licence ODbL.