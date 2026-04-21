L'image que vous avez créée durant l'étape précédente n'est accessible que sur la machine virtuelle l'ayant construite. Si vous ajoutez une seconde machine virtuelle à votre cluster Docker Swarm, alors cette seconde machine ne pourra pas exécuter un conteneur de votre image personnalisée.

Pour régler cela, il est nécessaire de mettre à disposition l'image dans un espace accessible à toutes les machines virtuelles.  
Sur Docker Hub, créez un repository (espace de stockage pour une image) en accès public puis uploadez l'image sur le Docker Hub.

Créez un repository sur le Docker Hub : https://hub.docker.com/repositories/  
Article détaillant le processus de publication d'une image sur Docker Hub : https://www.geeksforgeeks.org/docker-publishing-images-to-docker-hub/#how-to-push-docker-image-to-dockerhub-faqs#how-to-use-docker-full-tag-name-and-push-the-docker-image-to-docker-hub