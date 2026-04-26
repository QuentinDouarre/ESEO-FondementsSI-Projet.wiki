> [!IMPORTANT]  
> Cette tâche n'est pas faisable si je vous ai fourni des machines virtuelles sur Azure.

Le réseau de management nouvellement créé doit être utilisé pour le service SSH et les autres réseaux ne doivent pas avoir accès au service SSH. Cela fait partie de la notion de segmentation réseau que vous avez commencée à mettre en place.

Modifiez la configuration du service SSH de votre (ou vos) machine(s) virtuelle(s) afin de n'autoriser les connexions que sur l'interface réseau du réseau de management.  

Page web expliquant comment réaliser cette tâche : https://access.redhat.com/solutions/260463