# 2. Mail

##  2.1 Nous avons mis le conteneur Docker de manière suivante
* `docker pull tvial/docker-mailserver:latest`

## 2.2 On télécharge les composants pour faire fonctionner le mail
* `sudo curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; sudo chmod a+x ./setup.sh`
* `sudo curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist`
* `sudo curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist`

## 2.3 On active le SpamAssassin (antispam), Clamav (l'antivirus), Postgrey(filtre par liste grise) et Fail2ban(bannissement d'adresse mail) dans le fichier .env et docker-compose.yml
* `environment:
   ENABLE_SPAMASSASSIN=1`
* `environment:
   ENABLE_CLAMAV=1 `
* `environment:
   ENABLE_POSTGREY=1`
* `environment:
   ENABLE_FAIL2BAN=1`

## 2.4 On génère un fichier de config fail2ban-jail.conf

## 2.5 Activation du fetchmail dans docker-compose.yml
* `environement: 
  -ENABLE_FETCHMAIL=1`

## 2.6 Générer le fichier de config fetchmail.cf et le placer dans le dossier mail


## 2.7 On installe Docker-comopose avec la commande suivante
* `sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose`

## 2.8 Ensuite on les permissions de Docker-compose pour qu'il puisse accéder aux fichiers qu'il en a besoin
* `sudo chmod +x /usr/local/bin/docker-compose`

## 2.9 Vérifier la version de Docker-compose
* `sudo docker-compose --version`

## 2.10 Ajout du mail
* `sudo ./setupsh email add contact@wt4.ephec-ti.be
 Le mot de passe qu'on désire`
 * `sudo ./setupsh email add b2b@wt4.ephec-ti.be
 Le mot de passe qu'on désire`
 * `sudo ./setupsh email add fred.dubois@wt4.ephec-ti.be
 Le mot de passe qu'on désire `

## 2.11 Création d'une clé dkim qui permet d'ajouter une signature à l'en-tête
* `sudo ./setup.sh config dkim`

## 2.12 Aller dans le fichier suivant
* `cd /config/opendkim/keys/wt4.ephec-ti.be`

## 2.13 Copier la clé de mail.txt et la mettre dans le fichier de zone

## 2.14 On test le fichier de zone et on reset docker bind et le container du mail pour que tout fonctionne
