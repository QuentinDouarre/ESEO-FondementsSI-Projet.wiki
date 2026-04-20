Durant les TP, vous avez d'ores et déjà exécuté 2 serveurs web sur la même machine virtuelle. Pour cela, vous avez fait l'installation une première fois sans conteneur (la modification du port d'écoute d'un des deux serveurs web avait donc été nécessaire) et une seconde fois avec des conteneurs grâce à l'un des services Docker Swarm.

Pour ce projet, inspirez-vous du fichier docker-compose.yml que vous avez construit lors des TP pour répondre aux exigences suivantes (certaines peuvent être déjà satisfaites) :
- Nginx
  - Image durcies (*hardened*) officielle de Docker [https://hub.docker.com/r/docker/nginx-unprivileged](https://hub.docker.com/r/docker/nginx-unprivileged)
  - Redirection du port d'écoute du conteneur sur le port 8081 de la machine virtuelle
  - Le service se nomme web-nginx
- Apache httpd
  - Image durcies (*hardened*) officielle de Docker [https://hub.docker.com/r/docker/apache-httpd](https://hub.docker.com/r/docker/apache-httpd)
  - Redirection du port d'écoute du conteneur sur le port 8082 de la machine virtuelle
  - Le service se nomme web-httpd

> [!NOTE]
> Les images Docker Hardened Images (DHI) sont des images durcies (*hardened*) officiellement maintenues par Docker : elles sont construites avec un minimum de paquets et s'exécutent en tant qu'utilisateur non-root par défaut, ce qui réduit considérablement la surface d'attaque. Le nom de l'image à utiliser est `docker/nginx-unprivileged` et `docker/apache-httpd`.