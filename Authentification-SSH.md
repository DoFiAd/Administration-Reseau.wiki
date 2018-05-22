Il nous fallait dans un premier temps pouvoir avoir accès à notre vps.
Pour le faire de façon sécurisée, il nous fallait utiliser le **protocole SSH** (Secure Shell).
L'authentification se fait à l'aide de **clés publiques** (distribuée sur les systèmes auxquels on souhaite se connecter) et de **clés privées** (reste uniquement sur le poste à partir duquel on se connecte).


***


Nous avons donc procédé de la sorte : 

1. Créer un utilisateur ainsi que son mot de passe

     `adduser [utilisateur]`

     `passwd [mot_de_passe]`

1. Générer ses clés RSA (chiffrées)

     `ssh-keygen -t rsa -b 4096 -f ./id_rsa`

1. Via puttyGen, obtenir un .ppk de sa clé privée

1. Utiliser cette dernière pour se connecter à son VPS

1. Il faut maintenant désactiver la connexion en root en modifiant le fichier ssh_config

     `PermitRootLogin no`

1. Pour finir, redémarrer le service ssh à l'aide de la commande 

     `service ssh restart`


***


Personnellement, nous avons dans un premier temps décidé de répéter ces étapes pour chacun de nos vps avant de prendre la décision de réaliser l'entièreté du projet sur un seul vps : le _filipsh@vps517671_