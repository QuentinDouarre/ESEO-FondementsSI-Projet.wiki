> [!NOTE]  
> Docker s'appuie sur une fonctionnalité native de Linux appelée les control groups. Il est tout à fait possible de réaliser cette limitation pour n’importe quel programme.

Plusieurs conteneurs peuvent s'exécuter sur la même machine virtuelle. Si un conteneur utilise une très grande quantité de mémoire RAM de façon constante, alors les autres conteneurs risquent de tomber en erreur faute de mémoire suffisante. Pour pallier ce problème, Docker permet de limiter la quantité de ressources disponibles à un conteneur (autant sur l'aspect RAM que processeur).

Dans votre fichier docker-compose.yml, faites en sorte que le conteneur exécutant nginx ne puisse prendre que 128 Mo de RAM au maximum.

Documentation de Docker : [https://docs.docker.com/reference/compose-file/services/](https://docs.docker.com/reference/compose-file/services/)  
Article présentant la mise en place de la limitation des ressources disponibles : [https://www.baeldung.com/ops/docker-memory-limit](https://www.baeldung.com/ops/docker-memory-limit)

Pour vérifier que votre limitation fonctionne correctement, vous pouvez utiliser la commande suivante pour simuler l'utilisation de plus en plus grande de la mémoire :  
```bash
docker exec <ID DE VOTRE CONTENEUR> bash -c 'MB=0; while true; do ARRAY+=($(dd if=/dev/zero bs=10M count=1 2>/dev/null | tr "\0" "1")); MB=$((MB+10)); echo "Mémoire utilisée: $MB MB"; sleep 1; done'
```
La commande va s'arrêter lorsque le système d'exploitation tue le processus utilisant le plus de mémoire dans le conteneur (en l’occurrence, notre commande de test).  
Si vous ouvrez un autre terminal connecté en SSH, vous pouvez voir l'évolution de la mémoire RAM allouée au conteneur grâce à la commande `docker stats`.