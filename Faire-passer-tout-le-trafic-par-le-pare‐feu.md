> [!IMPORTANT]  
> Cette tâche n'est pas faisable si je vous ai fourni des machines virtuelles sur Azure.

La passerelle est le chemin par lequel tout le trafic d’un ordinateur est acheminé pour communiquer avec une autre machine. Sur un ordinateur Windows, vous pouvez afficher la passerelle en exécutant la commande `ipconfig` dans le terminal.

Pour chaque machine virtuelle, modifiez sa passerelle afin que tout le trafic passe par la machine virtuelle agissant comme pare-feu. Vous devrez autoriser certaines routes entrantes et sortantes pour vos machines virtuelles.