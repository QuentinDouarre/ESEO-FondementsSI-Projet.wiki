Il est fortement conseillé d’avoir réalisé les tâches sur Dockerfile avant de faire celle-ci.

Suite à la tâche précédente, vous avez 2 applications web accessibles sur votre machine virtuelle. Ces 2 applications web servent les pages d’accueil par défaut.

Créez une image personnalisée se basant sur les Docker Hardened Images (instruction `FROM` dans le fichier Dockerfile) et incorporant un fichier index.html contenant votre nom et le nom de l’application web (nginx ou Apache httpd suivant l’image de base).

Mettez en ligne cette image sur le Docker Hub puis remplacez l’image initialement exécutée par la vôtre.