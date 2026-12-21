# Jardin Go et Échecs

Application installable (PWA) qui fonctionne **hors ligne** : go et échecs, contre l'ordinateur ou à deux sur le même téléphone, avec un tuteur qui explique chaque coup.

## Dossiers
- `www/` : l'application prête à mettre en ligne (index.html, manifest, service worker, icônes).
- `src/app.html` : le code source du jeu. Après une modification, lancez `python3 build.py` pour régénérer `www/index.html`.

## Mettre l'app sur votre téléphone (gratuit, ~5 minutes)
1. Allez sur https://app.netlify.com/drop (compte gratuit).
2. Glissez-déposez le dossier `www` : vous obtenez une adresse du type `https://xxx.netlify.app`.
3. Ouvrez cette adresse sur le téléphone :
   - **Android (Chrome)** : menu ⋮ → « Installer l'application ».
   - **iPhone (Safari)** : bouton Partager → « Sur l'écran d'accueil ».
4. Ouvrez l'app une fois avec internet. Ensuite elle marche en mode avion.

Autre option : GitHub Pages (mettre le contenu de `www` dans un dépôt, puis Settings → Pages).

## Plus tard : publier sur le Play Store / l'App Store (Capacitor)
```bash
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor/ios
npx cap init "Jardin" fr.jardin.jeux --web-dir www
npx cap add android      # puis : npx cap open android  (Android Studio)
npx cap add ios          # nécessite un Mac avec Xcode
```
Coûts : Google Play 25 $ une fois, Apple 99 $/an.
