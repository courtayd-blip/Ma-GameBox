# Ma GameBox

Première version de l'application PWA.

## Publication avec GitHub Pages
1. Crée un dépôt GitHub nommé `ma-gamebox` (ou utilise un dépôt existant).
2. Dépose `index.html`, `manifest.json` et `sw.js` à la racine du dépôt.
3. Dans Settings > Pages, choisis `Deploy from a branch`, branche `main`, dossier `/ (root)`.
4. Attends la publication puis ouvre l'adresse GitHub Pages du dépôt.
5. Sur Android/Chrome : menu ⋮ > Ajouter à l'écran d'accueil / Installer l'application.

## Jeux inclus
2048, Memory, Snake, Quiz express, Réflexes et Nombre mystère.
Les scores et favoris sont stockés localement dans le navigateur.
Le service worker met en cache les fichiers de l'application pour une utilisation hors ligne après le premier chargement.

Note : cette version est une première base. Le mode hors ligne dépend du premier chargement en ligne et du support PWA du navigateur.
