Notre mission consiste ici en la réalisation d'une infrastructure réseau pour la société (fictive) "**Woddy Toys**".
Nous utiliserons pour se faire les vps mis à notre disposition. Les différentes parties de ce réseau (DNS, web, mail, voiIp, partage de fichiers) seront séparées dans des conteneurs Docker. 

**Woddy Toys** fabrique de manière artisanale des jouets en bois. Ils disposent d'un atelier où sont fabriqués les jouets, un hangar de stockage d’où partent les produits vers les revendeurs, et un bureau où travaillent les employés.
Leurs infrastructure réseau se faisant vieillissante, l'entreprise souhaite la remplacer en la délocalisant chez un consultant informatique. 

**Cahier des charges** :
Proposer une architecture permettant la mise en place de ces trois services Web ([www.wt4.ephec-ti.be](www.wt4.ephec-ti.be), [b2b.wt4.ephec-ti.be](b2b.wt4.ephec-ti.be) et [intranet.wt4.ephec-ti.be](intranet.wt4.ephec-ti.be))
1. Le premier sera le site dit "vitrine" dans lequel l'entreprise pourra présenter les articles qu'elle confectionne.
1. Le second sera un site dynamique en relation avec une base de donnée. Celui-ci sera destiné aux revendeurs désireux de passer commande chez Woody Toys.
1. Pour finir, l'entreprise souhaiterait la création d'un intranet qui s'adresserait aux employés. Ceux-ci doivent pouvoir avoir accès à internet. 

