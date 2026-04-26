Lorsque l'on crée une infrastructure, une bonne pratique consiste à découper le réseau en segments qui correspondent à leur utilité.  
Dans notre cas, il est préférable de segmenter le réseau utilisé pour le management (nom donné pour les opérations techniques permettant d'accéder à la machine, par exemple SSH) du réseau utilisé pour l'exécution des applications (dans notre cas, les services Docker Swarm).

Prenez le réseau d'adresses privées de classe B et calculez le segment permettant d'obtenir 5 000 adresses IP.  
Vous devez obtenir la première adresse IP (adresse du réseau), la deuxième adresse IP (première adresse du réseau utilisable) et la dernière adresse IP (adresse de broadcast du réseau).

Pour rappel, un exercice corrigé avec la méthode de calcul se trouve dans le diaporama de l'une des séances.