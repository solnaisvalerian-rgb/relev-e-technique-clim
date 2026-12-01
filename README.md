# Clim’Relevé

Application web progressive de relevé technique pour installations de climatisation.

## Mise en ligne sur GitHub Pages
1. Créez un dépôt GitHub nommé `clim-releve`.
2. Décompressez l’archive et ajoutez tous les fichiers à la racine du dépôt.
3. Dans **Settings → Pages**, choisissez **Deploy from a branch**, branche `main`, dossier `/(root)`, puis **Save**.
4. Ouvrez l’adresse publiée avec votre téléphone ou ordinateur.

## Utilisation hors connexion
Ouvrez d’abord l’application en ligne afin que le navigateur mette en cache les fichiers. Sur un navigateur compatible, utilisez « Ajouter à l’écran d’accueil » ou « Installer l’application ». Les données sont stockées localement dans le navigateur. L’onglet « Mes relevés » affiche l’archive locale : vous pouvez ouvrir, modifier ou supprimer chaque relevé. Le bouton « Nouveau relevé » crée un dossier distinct.

## Sauvegarde et transfert
Utilisez **Exporter le chantier** pour télécharger un fichier JSON qui contient les informations et les photos. Pour récupérer un dossier, utilisez **Importer** sur l’autre appareil.

## À savoir
- Les données ne sont pas synchronisées entre appareils et ne sont pas envoyées sur un serveur.
- Vider les données du navigateur peut supprimer les relevés locaux : exportez régulièrement vos dossiers.
- La génération PDF utilise la fonction d’impression du navigateur : choisissez « Enregistrer au format PDF ».
- Les informations électriques relevées ne constituent pas une validation de dimensionnement ou de conformité. Les choix techniques doivent être vérifiés par une personne qualifiée.
- Cette première version est une base fonctionnelle. Les comptes multi-techniciens et la synchronisation partagée sont prévus pour une évolution ultérieure.
