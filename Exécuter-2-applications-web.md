Durant les TP, vous avez d'ores et déjà exécuter 2 serveurs web sur la même machine virtuelle. Pour cela, vous avez fait l'installation une première fois sans conteneur (la modification du port d'écoute d'un des deux serveurs web avaient donc été nécessaire) et une seconde fois avec des conteneurs grâce à un des services Docker Swarm.

Pour ce projet, inspirez-vous du fichier docker-compose.yml que vous avez construit lors des TP pour répondre aux exigences suivantes (certaines peuvent être déjà satisfaites) :
- Nginx
  - Image provenant de Bitnami [https://hub.docker.com/r/bitnami/nginx](https://hub.docker.com/r/bitnami/nginx) 
  - Redirection du port d'écoute du conteneur sur le port 8081 de la machine virtuelle
  - Le service se nomme web-nginx
- Apache httpd
  - Image provenant de Bitnami [https://hub.docker.com/r/bitnami/apache](https://hub.docker.com/r/bitnami/apache)
  - Redirection du port d'écoute du conteneur sur le port 8082 de la machine virtuelle
  - Le service se nomme web-httpd