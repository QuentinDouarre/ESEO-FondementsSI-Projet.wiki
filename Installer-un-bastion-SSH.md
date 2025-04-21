Pour ce projet, nous utiliserons [Teleport](https://goteleport.com), un bastion SSH populaire basé sur une interface web.

L’installation de Teleport doit se faire en dehors des services du cluster Swarm. Vous pouvez donc l’installer sur l’une des machines du cluster ou sur une machine virtuelle dédiée.

Vous pouvez vous baser sur la documentation officiel du logiciel : https://goteleport.com/docs/get-started/  
Ce tutoriel fournit ausi des instructions pour l’installation : https://www.it-connect.fr/comment-deployer-un-bastion-dadministration-avec-la-solution-open-source-teleport/

Veuillez noter que vous ne pourrez pas générer de certificat signé par Let’s Encrypt pour Teleport. Au lieu de cela, vous pouvez utiliser le certificat de Traefik.me, comme expliqué dans le module `Docker Swarm et Traefik`.