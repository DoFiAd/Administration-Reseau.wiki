### NGINX
   Pour gérer notre infrastructure WEB qui concerne les trois sites, nous avons choisi d'utiliser le serveur NGINX. 
**Pourquoi ?**
Nginx est réputé pour ses performances et sa faible consommation mémoire. Cela vient de son architecture : au lieu de dédier un processus ou un thread pour traiter chaque requête, il utilise un modèle événementiel. Cela lui permet notamment de tenir un grand nombre de connexions simultanées sans voir sa consommation mémoire s'envoler. Des sites connus comme Wordpress, github et SourceForge l'ont choisi pour cette raison. 

### Configuration
   **Installation du NGINX**
   `sudo docker run --name=nginx -d -p 80:80 -p 443:443 -v /home/filippsh/siteWeb:/usr/share/nginx/html:rw nginx`

   **Mise en place des dossiers**
   Création des dossiers dans notre VPS : répertoire **sites** qui contiendra des sous-répertoires 
* **sites**

* * **www** 
* * **b2b** 
* * **intranet**