# HITIHAUNUI — Répertoire de chansons

Appli web (un seul fichier HTML) : styles colorés, langues personnalisées, medleys, répétition, horloge / décompte / alarme, import / export.

## Mettre en ligne avec GitHub Pages
1. Crée un dépôt GitHub (par ex. `hitihaunui`).
2. Envoie tous les fichiers de ce dossier à la racine du dépôt.
3. Dépôt → **Settings → Pages** → *Deploy from a branch* → branche `main`, dossier `/ (root)` → **Save**.
4. Après une minute, l'appli est sur `https://TON-NOM.github.io/hitihaunui/`.
5. Sur téléphone : ouvre le lien, puis menu du navigateur → **Ajouter à l'écran d'accueil**.

## Fichiers
- `index.html` : toute l'application
- `manifest.json`, `icon-192.png`, `icon-512.png` : installation sur l'écran d'accueil
- `sw.js` : fonctionnement hors connexion
- `.nojekyll` : GitHub sert les fichiers tels quels

## Sauvegarde
Les données restent dans l'appareil. Utilise **Réglages → Importer / Exporter** pour garder une copie ou changer d'appareil.
