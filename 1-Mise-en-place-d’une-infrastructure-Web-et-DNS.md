# 1. WEB et DNS

## 1.1 Construction d'un conteneur bind
`sudo docker pull sameersbn/bind:latest`

## 1.2 Démarrage de bind
`sudo docker run --name=bind -d --restart=always --publish 53:53/tcp --publish 53:53/udp --env='WEBMIN_ENABLED=false' -v /home/filippsh/bind/:/data sameersbn/bind:latest`

## 1.3 Accès à bind
`sudo docker exec -it bind bash`

## 1.4 Modification du fichier named.conf.local
`
zone "wt4.ephec-ti.be."{ 

type master; 

file "/etc/bind/zones/db.wt4.ephec-ti.be"; 

};`

## 1.5 Modification du fichier named.conf.options
`
options { 

directory "/var/cache/bind"; 

forwarders { 

8.8.8.8; 

8.8.4.4; 
}; 


dnssec-validation auto; 


auth-nxdomain no; 

listen-on {any;}; 

listen-on-v6 {any;}; 

};`

## 1.5 