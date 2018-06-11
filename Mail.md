# 3. Mail

##  3.1 Nous avons mis le conteneur Docker de manière suivante: 
`docker pull tvial/docker-mailserver:latest`

## 3.2 On télécharge les composants pour faire fonctionner le mail: 
`sudo curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; sudo chmod a+x ./setup.sh
sudo curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist
sudo curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist`

## 3.3 On ajoute le antispam
`environment:
  - ENABLE_SPAMASSASSIN=1`
## 3.3 On installe Docker-comopose avec la commande suivante
`sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose`

## 3.4 Ensuite on les permissions de Docker-compose pour qu'il puisse accéder aux fichiers qu'il en a besoin
`sudo chmod +x /usr/local/bin/docker-compose`

## 3.5 Vérifier la version de Docker-compose
`sudo docker-compose --version`

## 3.6 Ajout du mail
`sudo ./setupsh email add contact@wt4.ephec-ti.be
 Le mot de passe qu'on désire
 sudo ./setupsh email add b2b@wt4.ephec-ti.be
 Le mot de passe qu'on désire
 sudo ./setupsh email add fred.dubois@wt4.ephec-ti.be
 Le mot de passe qu'on désire `

## 3.7 Création d'une clé dkim qui permet d'ajouter une signature à l'en-tête
`sudo ./setup.sh config dkim`

## 3.8 Aller dans le fichier suivant
`cd /config/opendkim/keys/wt4.ephec-ti.be`

## 3.9 Copier la clé de mail.txt et la mettre dans le fichier de zone

## 3.10 On test le fichier de zone et on reset docker bind et le container du mail pour que tout fonctionne
