Afin d'accéder au site sur votre smartphone ou sur votre tablette, il faut récupérer votre adresse IP local. 
Pour cela, il faut aller sur votre invite de commande et lancer la commande ipconfig (sous windows) ou ifconfig (sous linux). 
Ensuite il faut aller sur le site en modifiant "localhost" par votre adresse IP local. 
Si cela, ne fonctionne pas, vérifier que wampserver est bien lancé sur votre ordinateur et que dans le fichier httpd.conf du dossier /wamp/www/ possède bien la ligne "Allow from all3 dans le paragraphe <Directory "c:/wamp/www/">. Cette balise doit contenir :

***
#  onlineoffline tag - don't remove
Order Deny,Allow
Allow from all
***

Si le problème persiste ou affiche l'erreur 403, paramétrer votre pare feu en ajouter un port, en vous aidant du tutoriel figurant sur ce site http://windows.microsoft.com/fr-fr/windows/open-port-windows-firewall#1TC=windows-7 .
Après ces différentes manipulations, vous n'aurez aucun problème pour accéder au site sur votre support.