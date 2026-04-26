> [!IMPORTANT]  
> Cette tâche n'est pas faisable si je vous ai fourni des machines virtuelles sur Azure.

Suite à la désactivation du DHCP sur tous les réseaux, les machines virtuelles n’obtiendront plus d'adresse IP automatiquement. Il est donc nécessaire de leur affecter une adresse fixe.

Connectez-vous en SSH sur chaque machine virtuelle, puis renseignez l'adresse IP qui avait été attribuée par DHCP à chaque machine virtuelle dans les fichiers de configuration afin de la fixer.