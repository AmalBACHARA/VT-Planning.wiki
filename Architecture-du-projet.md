Pour la réalisation du projet, nous avons récupéré le code des personnes de l'an passé ([Projet-R-D](https://github.com/edmondsnadane/Projet-R-D)). Nous avons donc gardé leur architecture qui était très bien agencé.

Concernant cette architecture, le projet est divisé en plusieurs dossiers afin de mieux se retrouver:

* |--- API/ 
* |--- BD/ 
* |--- config/ 
* |--- css/
* |--- Doc_tmpls/
* |    |--- tmpls/
* |--- img/
* |--- js/
* |--- RSS/
* |--- RSSetudiant/
* |--- script/
* |--- template/
* |    |--- include/
* |--- templates_c/
* |--- .gitignore/
* |--- index.php/


* API : dans ce dossier se trouve toutes les librairies utilisées dans le projet, tels que BootStrap, Smarty...
* config : ce dossier possède le fichier config.php permettant la connexion à la base de donnée, c'est dans ce fichier que le nom de la base utilisée est ajouté.
* RSS : ce dossier possède tous les fichiers pour les flux rss généraux
* RSSEtudiant : ce dossier possède tous les fichiers pour les flux rss pour le profil étudiant
* css : dans ce dossier se trouve tous les fichers de style
* img : il contient toutes les images utilisées dans l'interface
* js : à partir de ce dossier, toutes les fonctionnalités de l'interface sont générées grâce à du code javascript (gestion des affichages des pages selon les actions et l'utilisateur)
* script : dans ce dossier vous trouverez tous les fichiers .php pour la mise en place des requêtes SQL pour l'appel de la base de données, il y a aussi le fichier EventCalendar.php où l'appel du calendrier de l'utilisateur est fait. Si la base de données venait à être modifiée, il faudra modifier les requêtes utilisés dans ces fichiers
* template : dans ce dossier se trouve tous les template d'affichage de l'interface. En cas de modification de l'interface, ceux sont ces fichiers qui doivent être modifiés

De plus vous trouverez un fichier index.php qui permet l'accès à l'interface.
