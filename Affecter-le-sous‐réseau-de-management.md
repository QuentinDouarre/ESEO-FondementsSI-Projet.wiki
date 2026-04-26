> [!IMPORTANT]  
> Cette tâche n'est pas faisable si je vous ai fourni des machines virtuelles sur Azure.

Grâce au réseau calculé dans la section précédente, il est maintenant possible d'affecter à votre (ou vos) machine(s) virtuelle(s) une adresse IP dans le réseau.

Dans VirtualBox et la partie "Outils", créez un nouveau réseau de type `NAT Networks` et ayant l'IPv4 calculée précédemment. Laissez le DHCP activé et n'activez pas l'IPv6.  

Dans VirtualBox, changez la configuration de votre (ou vos) machine(s) virtuelle(s) en ajoutant une interface réseau de type "NAT Network" puis redémarrez votre (ou vos) machine(s) virtuelle(s).

Dans VirtualBox et la partie "Outils", supprimez les redirections de port du réseau initial qui sont liées à SSH puis recréez-les sur le réseau que vous venez de créer.  
Il est possible que la redirection de port nécessite un redémarrage de votre PC pour fonctionner correctement.

