Pour tester que la bascule des services Swarm fonctionne correctement lorsqu'un nœud du cluster a une défaillance, il faut tout simplement couper éteindre la 1ère machine virtuelle.

Les services devraient automatiquement basculer sur la seconde machine virtuelle du cluster après quelques secondes.  
Connectez-vous en SSH sur la deuxième machine virtuelle puis faites la commande `docker ps` pour voir les conteneurs s'exécutant sur la machine virtuelle.  
Vous pouvez aussi faire la commande `docker service ls` pour voir si tous les replicas s'exécutent.