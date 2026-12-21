# Jardin Go et Échecs

Go et échecs avec un tuteur qui explique chaque coup. Fonctionne **hors ligne** : contre l'ordinateur ou à deux sur le même téléphone.

## Installer sur Android

1. Sur le téléphone, ouvrez ce lien dans Chrome :
   **https://github.com/Nero5922/jardin-go-echecs/releases/latest/download/jardin-go-echecs.apk**
2. Le fichier `jardin-go-echecs.apk` se télécharge. Ouvrez-le (notification de téléchargement, ou appli « Fichiers » → Téléchargements).
3. Si Android demande l'autorisation d'installer des applications inconnues : **Paramètres** → autoriser **Chrome** (ou « Fichiers »), puis revenez et touchez **Installer**.
4. Si Google Play Protect affiche un avertissement : **Plus de détails** → **Installer quand même**. C'est normal pour une application qui ne vient pas du Play Store.

L'icône **Jardin** apparaît dans la liste des applications.

**Mise à jour** : téléchargez à nouveau le lien ci-dessus et installez par-dessus. Vos parties en cours sont conservées.

## Comment c'est fait

- `index.html` : tout le jeu (go, échecs, tuteurs).
- `android/` : petite application Android qui affiche le jeu, sans internet.
- `.github/workflows/android.yml` : à chaque modification, GitHub fabrique l'APK et le publie dans **Releases**.
- `manifest.webmanifest`, `sw.js` : version web installable (si GitHub Pages est activé un jour).

La clé `android/jardin.keystore` sert seulement à signer l'APK pour une installation directe. Elle n'est pas destinée au Play Store.
