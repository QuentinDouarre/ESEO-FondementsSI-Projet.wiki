> [!IMPORTANT]  
> Cette tâche n'est pas faisable si je vous ai fourni des machines virtuelles sur Azure.

Le serveur DHCP que vous avez configuré n'est pas utilisé par votre (vos) autre(s) machine(s) virtuelle(s) car la configuration du réseau de VirtualBox intègre déjà un serveur DHCP.

Sur VirtualBox, dans l'onglet "Outils", désactivez le DHCP automatique sur le réseau de service.  

Vous pouvez tester que tout fonctionne en redémarrant les autres machines virtuelles puis en vérifiant l'adresse IP assignée.