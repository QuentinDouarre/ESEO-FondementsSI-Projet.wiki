> [!IMPORTANT]  
> Cette tâche n'est pas faisable si je vous ai fourni des machines virtuelles sur Azure.

Le réseau de management ne doit pas être utilisé par Docker Swarm pour fonctionner (un réseau lui étant dédié est déjà présent).

Vérifiez que l'`advertise address` et la `listen address` utilisent bien le réseau de service et non celui de management grâce à la commande `docker node inspect self --pretty` qui ne doit contenir que des adresses IP dans le réseau de service.

Si ce n'est pas le cas, il sera nécessaire de détruire le cluster Docker Swarm et de le recréer en définissant les arguments `--advertise-addr` et `--listen-addr`.