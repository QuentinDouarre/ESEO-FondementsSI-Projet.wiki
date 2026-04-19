Le principe du healthcheck est de vérifier à intervalles réguliers si le programme exécuté dans le conteneur fonctionne correctement ou non. Cette vérification permet de déclencher des actions comme le redémarrage automatique du conteneur en cas de défaillance.

Dans votre fichier docker-compose.yml, ajoutez une notion d'healthcheck à votre conteneur exécutant nginx pour exécuter une commande `curl` toutes les minutes et redémarrant le service après 3 vérifications en erreur.

Comme toujours, vous trouverez toutes les informations nécessaires dans la documentation de Docker : [https://docs.docker.com/reference/compose-file/services/](https://docs.docker.com/reference/compose-file/services/)  
Vous pouvez aussi vous référer à cet article : [https://www.warp.dev/terminus/docker-compose-health-check](https://www.warp.dev/terminus/docker-compose-health-check)  

Pour simuler un problème sur le conteneur et vérifier que votre healthcheck le détecte bien, vous pouvez changer la configuration du nginx s'exécutant dans le conteneur pour renvoyer des erreurs 503 à chaque requête :  
```bash
docker exec -it <ID DU CONTENEUR> bash
echo 'return 503;' > /etc/nginx/conf.d/temporarily_down.conf
nginx -s reload
```
A la suite de ce test, lorsque vous faites un `docker service ps`, le service devrait dans un premier temps être unhealthy puis un nouveau conteneur devrait remplacer l'ancien. Si ce comportement n'est pas constaté alors votre healthcheck ne fonctionne pas correctement. Une capture d'écran du service unhealthy est obligatoire pour valider cette tâche.