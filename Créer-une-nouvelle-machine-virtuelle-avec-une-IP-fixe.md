> [!IMPORTANT]  
> Cette tâche n'est pas faisable si je vous ai fourni des machines virtuelles sur Azure.

> [!WARNING]  
> Il se peut que vous n'ayez pas assez de RAM pour réaliser cette tâche, si tel est le cas, vous pouvez réutiliser une machine virtuelle existante pour la suite de cette partie (et donc passer cette étape).

Sur VirtualBox, créez une machine virtuelle (512 Mo de RAM suffiront amplement) puis affectez une adresse IP fixe dans ses fichiers de configuration. Si vous avez correctement compris le but du DHCP, vous devriez comprendre pourquoi la machine virtuelle servant de serveur DHCP doit avoir une IP fixe. L'adresse IP doit être comprise dans les adresses du réseau de service et ne pas déjà être attribuée à une autre machine virtuelle (vous pouvez fixer l'adresse IP obtenue grâce au DHCP pour cette machine virtuelle).

Il n'est pas nécessaire d'installer Docker sur cette machine virtuelle.

Si vous avez déjà réalisé les tâches concernant le réseau de management, n'oubliez pas de lui affecter une interface réseau dans le réseau de management.