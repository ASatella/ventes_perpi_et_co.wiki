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

##### Authentification
> - Au premier lancement du logiciel vous arrivez sur l'écran d'authentification, l'écran d'authentification vous permettra de remplir les informations de connexion au SGBD ainsi que les informations de connexion du personnel.
>   - IP/Nom du serveur : Sera renseigné dans ce champ le nom ou l'ip du serveur hébergeant MySQL
>   - Port : Dans ce champ sera renseigné le port de connexion à MySQL (par défaut: 3306)
>   - Nom de la BDD : Dans ce champ il faudra écrire le nom de la BDD crée dans [Prérequis concernant la BDD (Base de données)](https://github.com/ASatella/ventes_perpi_et_co/wiki/Utilisation#pr%C3%A9requis-concernant-la-bdd-base-de-donn%C3%A9es)
>   - Nom d'utilisateur SGBD : Ici il faudra écrire le nom d'utilisateur servant à se connecter au gestionnaire de SGBD (ex: phpMyAdmin)
>   - Mot de passe SGBD : Ici il faudra renseigner le mot de passe servant à se connecter au gestionnaire de SGBD
>   - Nom d'utilisateur personnel :  Sera à renseigner ici votre nom d'utilisateur ou celui du personnel qui va se connecter
>   - Mot de passe personnel : Sera à écrire ici votre mot de passe ou celui du personnel qui va se connecter
> - Si vous avez importé le script `script_remplissage.sql` dans votre SGBD vous aurez accès à deux comptes test pour tester les fonctionnalités du logiciel
>   - Un compte 'agent'
>   - Un compte 'administrateur'
> - Un texte d'état se situant sous le bouton 'Se connecter' vous informera de l'état de la connexion ou de possible erreur de saisie dans les champs

##### Accueil

> - Une fois la connexion effectué vous arrivé sur l'accueil. Ici, vous pourrez voir sous quel rôle vous êtes connecté(e) , et vous déconnecté(e) à l'aide du bouton 'Se déconnecter' qui vous ramenera à l'[Authentification](https://github.com/ASatella/ventes_perpi_et_co/wiki/Utilisation#accueil)

##### Gestion des clients

> - Sur la Gestion des clients vous pourrez voir les différents clients enregistrés, ajouter un(e) client(e) et modifier un(e) client(e) sélectionné(e). La liste des clients affichera le nom, le prénom, le courriel et le numéro de téléphone de chaque client

##### Gestion PAD

> - Une fois sur Gestion PAD vous pourrez avoir une liste des produits à vendre, ajouter des produits et modifier un produit sélectioné. La liste des produits affichera le nom, le tarif, le stock, la popularité et la catégorie du produit

##### Ventes PAD

> - Ventes PAD vous permettra de visualiser les ventes de tels produits à tels clients ainsi que leur quantité

##### Actions _(Reservé aux administrateurs)_

> - Dans Actions vous pourrez générer un jeu d'essai pour des produits, en précisant le nombre de produit à générer ainsi que la génération de catégorie pour les produits en précisant aussi le nombre de catégorie à générer.
> - Vous aurez aussi la possibilité de visualiser une liste du personnel qui affichera le nom d'utilisateur, le mot de passe, le nom, le prénom, le courriel, le numéro de téléphone et le profil de chaque membre

##### Statistiques _(Reservé aux administrateurs)_

> - Statistiques permettra d'avoir des statistiques de ventes tel que le nombre total de produit vendu