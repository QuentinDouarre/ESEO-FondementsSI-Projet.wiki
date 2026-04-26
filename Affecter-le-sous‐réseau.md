> [!IMPORTANT]  
> Cette tâche n'est pas faisable si je vous ai fourni des machines virtuelles sur Azure.

Grâce au réseau calculé dans la section précédente, il est maintenant possible d'affecter à votre (ou vos) machine(s) virtuelle(s) une adresse IP dans le réseau.

Dans VirtualBox et la partie Outils, créez un nouveau réseau de type `NAT Networks` et ayant l'IPv4 calculée précédemment. Laissez le DHCP activé et n'activez pas l'IPv6.

Dans VirtualBox, changez la configuration de votre (ou vos) machine(s) virtuelle(s) pour une interface réseau de type "NAT Network" puis redémarrez votre (ou vos) machine(s) virtuelle(s).

Les redirections de ports ne fonctionneront plus à cause du changement de réseau. Il faut les recréer dans la partie "Outils" en précisant l'adresse IP affectée à la machine virtuelle (commande `ifconfig` du package `net-tools`). Il est possible que la redirection de port nécessite un redémarrage de votre PC pour fonctionner correctement.

Vérifiez que votre (ou vos) machine(s) virtuelle(s) utilise(nt) bien votre nouveau réseau concernant le cluster Docker Swarm grâce à la commande `docker node inspect self --format '{{ .Status.Addr  }}'`. Si ce n'est pas le cas, il est conseillé de détruire le cluster puis de le recréer (`docker swarm leave` puis `docker swarm init`).

Ce réseau sera appelé "réseau de service" à partir de maintenant.