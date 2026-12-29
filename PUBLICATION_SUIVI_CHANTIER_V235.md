# Suivi de Chantier V2.3.5 — publication officielle

- Version : **2.3.5**, code **29**
- Package : `fr.suividechantier.app`
- [Télécharger l’APK signée](https://github.com/kgrandin49-star/grandinapk-downloads/releases/download/suivi-de-chantier-v2.3.5/SuiviDeChantier-v2.3.5-code29-SIGNEE.apk)
- [Voir la release](https://github.com/kgrandin49-star/grandinapk-downloads/releases/tag/suivi-de-chantier-v2.3.5)
- SHA-256 de l’APK : `4a16254b6a33e56be58b431c68923aee85bdf20d07e0680aae3dd1f4390fae63`
- SHA-256 du certificat : `c866aa7ce79b82adaf68727858d32ec16d6cfc3e0b953ae2f911fd4dd49fc50b`

Nouveautés : reçus PDF sans TVA entre particuliers, photos avant/après, partage SMS/e-mail, historique des corrections et changement de statut après émission du reçu.

Mise à jour sans désinstallation. Sauvegarder les chantiers au format JSON avant installation.


## Correctifs V2.3.5

- Correction des erreurs SQLite CursorWindow.
- Rétablissement de la création des chantiers.
- Correction du blocage du menu Outils.
- Optimisation du chargement des factures PDF.
- Conservation du schéma SQLite existant.
- Conservation du certificat de signature original.
- Validation fonctionnelle sur Samsung S26.

Compilation locale sous Termux.
Tests instrumentés compilés mais non exécutés.
Tests Robolectric non qualifiés sur ARM64.
