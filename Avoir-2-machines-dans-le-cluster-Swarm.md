> [!WARNING]  
> Il se peut que vous n'ayez pas assez de RAM sur votre PC pour réaliser cette tâche, si tel est le cas ne réalisez pas cette tâche.

Le principe d'un cluster est d'avoir plusieurs machines qui travaillent dans un même but. Lorsqu'une machine d'un cluster Docker Swarm se coupe (volontairement ou non) alors les autres machines reprennent l'ensemble des conteneurs qui s'exécutaient sur la machine éteinte.

Créez une nouvelle machine virtuelle (512 Mo de RAM suffiront), installez Docker puis ajoutez la machine virtuelle au cluster.  
Documentation de Docker pour ajouter un nœud au cluster : https://docs.docker.com/engine/swarm/swarm-tutorial/add-nodes/  
Pour créer un token : `docker swarm join-token manager`  
Documentation de Docker sur le raft consensus : https://docs.docker.com/engine/swarm/raft/

N'oubliez pas de vous connecter à votre compte Docker depuis cette nouvelle machine grâce à la commande `docker login`