# 3. VOIP

## 3.1 Installation de container docker Ubuntu
 * `sudo docker container run -ti -d --name=VoIp --restart on-failure:5 -p 5060:5060/tcp -p 5060:5060/udp ubuntu`

## 3.2 Ajout d'un serveur DNS connu pour pouvoir faire la mise à jour(impossible de faire la mise à jour sans ça)
 * `echo "nameserver 8.8.8.8" | tee /etc/resolv.conf > /dev/null`

## 3.3 Installation d'Asterisk pour pouvoir communiquer en VOIP
* `apt-get -y install apache2 asterisk`

## 3.4 Modifier le fichier /etc/asterisk/rtp.conf

 * `rtpstart=16384`
 * `rtpend=16394`

## 3.5 On démarre le asterisk
 * `/etc/init.d/asterisk start`

## 3.6 On modifie user.conf


[general]

fullname = New User

userbase = 6000

hasvoicemail = yes

vmsecret = 1234

hassip = yes

hasiax = yes


hasmanager = no




callwaiting = yes

threewaycalling = yes

callwaitingcallerid = yes

transfer = yes

canpark = yes

cancallforward = yes

callreturn = yes

callgroup = 1

pickupgroup = 1

nat = yes


[share](!)

type=friend                    ; Type d'objet SIP (friend = utilisateur)

host=dynamic                    ; Vous pouvez vous connecter a ce compte SIP a partir de n'importe quelle adresse IP

dtmfmode=rfc2833                ; Mode du DTMF

disallow=all                    ; Désactier tous les codecs

allow=ulaw                      ; Activer les codecs µlaw

context = work                  ; Contexte (exploité par le fichier extensions.conf



;nouveau utilisateur


[6001](template)                ; Numéro SIP et template utilisé

fullname = Fred Dubois          ; Nom complet de l'utilisateur (ce qui s'affichera sur le téléphone)

username = FDubois                      ; Nom d'utilisateur

secret=secret                   ; Mot de passe

## 3.7 De la même manière on modifie les fichiers suivants

* extensions.conf
* voicemail.conf