### Prérequis concernant la BDD (Base de données)
> - [Télécharger](https://github.com/ASatella/ventes_perpi_et_co/releases/download/F/scripts_sql.zip) les scripts SQL (Le lien se trouve aussi dans la séction [Informations     supplémentaires](https://github.com/ASatella/ventes_perpi_et_co/wiki/Informations-suppl%C3%A9mentaires))
> - Décompressez l'archive `scripts_sql.zip` contenant les scripts SQL
> - Connectez-vous à votre gestionnaire de SGBD (ex: phpMyAdmin)
> - Créer une BDD, vous pouvez la nommer comme vous le désirez mais l'encodage des caractères devra être en *utf8-general-ci*
> - Importez **en premier**  le fichier `script_creation_sql.sql`, ce script se chargera de créer toute les tables nécessaires à la bonne exécution du logiciel\
> Pour importer dans phpMyAdmin cliquez sur l'onglet 'Importer' ensuite sur 'Parcourir' sélectionnez le fichier que vous voulez importer ensuite cliquez sur 'Exécuter'
> - Vous pouvez ensuite importer le second fichier `script_remplissage.sql`, celui-là se chargera de remplir certaines tables pour pouvoir essayer directement le logiciel
----
### Utilisation du logiciel