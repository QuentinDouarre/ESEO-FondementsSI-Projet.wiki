Par défaut, Traefik affiche une page d'erreur lorsque aucune règle de redirection ne correspond à l'URL demandée par le navigateur ([erreur 404 du protocole HTTP](https://fr.wikipedia.org/wiki/Erreur_HTTP_404)). 

Grâce au système de label de Docker Swarm, créez un middleware qui affiche l'URL [https://www.bonjour404.fr](https://www.bonjour404.fr)  
Ce middleware doit être affecté à tous vos conteneurs exécutant une application web (n'oubliez pas d'affecter le middleware aux nouveaux conteneurs que vous créerez tout au long du projet)

Documentation de Traefik concernant les middlewares de gestion d'erreur : [https://doc.traefik.io/traefik/middlewares/http/errorpages/](https://doc.traefik.io/traefik/middlewares/http/errorpages/)