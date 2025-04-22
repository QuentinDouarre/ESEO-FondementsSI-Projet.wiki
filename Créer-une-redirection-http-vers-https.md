Afin d'éviter qu'un utilisateur se retrouve avec une erreur lorsqu'il accède à un site en HTTP, il est commun de réaliser une redirection HTTP vers HTTPS.

Dans votre fichier docker-compose.yml, à l'aide d'un middleware, créez une redirection du trafic HTTP vers HTTPS.  
Documentation de Traefik : https://doc.traefik.io/traefik/middlewares/http/redirectscheme/  
Vidéo YouTube sur la redirection HTTP vers HTTPS avec Traefik : https://www.youtube.com/watch?v=fZxt1ph8akA  

Pour vous assurer que votre middleware fonctionne, si vous faites une requête http grâce à `curl`, vous devrez avoir un code de réponse en 301 ou 302 (pour voir le code de réponse, utilisez l'argument `-v`)