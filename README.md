# Usine à films : versions

Ce dépôt contient seulement les installateurs d'Usine à films. Le code n'y est pas.

- **Télécharger** : page [Releases](https://github.com/le-zero-creator/usine-films-versions/releases/latest), fichier `UsineFilms-<version>-setup.exe`.
- **Mises à jour automatiques** : depuis la 1.0.0, le logiciel lit `latest.json` (version, lien, empreinte SHA-256, nouveautés). Il télécharge la nouvelle version, vérifie l'empreinte, puis propose « Installer maintenant » ou « Plus tard ».
- Une licence est nécessaire pour utiliser le logiciel.

Publier une nouvelle version :
1. Créer une release `vX.Y.Z` avec l'installateur en pièce jointe.
2. Mettre à jour `latest.json` : `version`, `url`, `sha256`, `taille` et 2 à 4 lignes de `notes`.
