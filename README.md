# EPS CM2 Sénégal & CFEE — Application Mobile (Tauri v2 / Rust)

Application hors-ligne pour les enseignants de CM2 au Sénégal :
- Conduite de séance étape par étape (6 étapes + minuteur circulaire + sifflet)
- Programme CM2 & épreuves pratiques du CFEE
- Chronomètre de terrain 0.01 s avec attribution directe aux élèves
- Base de données locale **IndexedDB** (observations, fiches sauvegardées, import/aperçu de PDF & images, sauvegarde JSON)

## Générer l'APK Android automatiquement (GitHub Actions)

1. Créez un dépôt sur GitHub et poussez ce dossier (`git push`).
2. Allez dans l'onglet **Actions** de votre dépôt GitHub : le workflow **Build Android APK (Tauri v2 / Rust)** démarre automatiquement.
3. À la fin du build, téléchargez l'artifact **EPS-CM2-Senegal-APK** contenant le fichier `.apk` prêt à installer sur votre téléphone Android.
