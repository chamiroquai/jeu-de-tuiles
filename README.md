# Mon jeu de tuiles

Jeu solo de pose de tuiles hexagonales et d'animaux, jouable au doigt sur iPhone.

## Jouer

Ouvre la page GitHub Pages du dépôt dans Safari, puis Partager > Sur l'écran d'accueil.
L'app s'ouvre alors en plein écran et fonctionne hors connexion.

## Données

Parties, barèmes et dessins importés restent sur l'appareil (stockage local du navigateur).
Rien n'est envoyé sur un serveur.

## Modifier

- `index.html` : tout le jeu. Les réglages (nombre de tours, barèmes par défaut) sont dans l'objet `CONFIG` en tête du script.
- `textures.js` : textures provisoires des terrains (voir `CREDITS.txt`).
- `sw.js` : cache hors connexion. Change `CACHE` (ex. `tuiles-v2`) à chaque mise à jour pour qu'elle arrive vite sur le téléphone.
