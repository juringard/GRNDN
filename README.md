# Croisière Grenadines : carte interactive

Appli web (PWA) : carte illustrée avec les 10 arrêts numérotés. On touche un numéro pour voir les trajets, le menu du midi et du soir.
Fonctionne hors connexion après la première ouverture.

## Mettre en ligne (GitHub Pages)
1. Sur github.com : **New repository**, nom `grenadines`, en **Public**.
2. **Add file > Upload files** : glisser TOUT le contenu de ce dossier (index.html, map.jpg, manifest.webmanifest, sw.js, .nojekyll et le dossier `icons`), puis **Commit changes**.
3. **Settings > Pages** : Source = *Deploy from a branch*, Branch = `main`, dossier `/ (root)`, **Save**.
4. Après une minute, l'adresse est : `https://TON-PSEUDO.github.io/grenadines/`

## Installer sur le téléphone
- iPhone (Safari) : Partager > **Sur l'écran d'accueil**.
- Android (Chrome) : menu ⋮ > **Installer l'application**.

## Faire une mise à jour
Remplacer les fichiers modifiés sur GitHub, puis changer `CACHE = 'grenadines-v2'` en `grenadines-v3` dans `sw.js` pour que les téléphones prennent la nouvelle version.
