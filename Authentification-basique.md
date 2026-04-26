L'authentification basique (Basic Auth) est un mécanisme d'authentification HTTP qui demande à l'utilisateur de saisir un identifiant et un mot de passe avant d'accéder à une ressource. Les credentials sont encodés en Base64 et transmis dans l'en-tête HTTP `Authorization`. Bien que simple à mettre en place, ce mécanisme doit impérativement être utilisé avec HTTPS pour être sécurisé, car le Base64 n'est pas un chiffrement.

Traefik permet de mettre en place ce type d'authentification via un middleware `basicAuth`. Les mots de passe doivent être hachés avec l'algorithme MD5, SHA1 ou bcrypt. Il est recommandé d'utiliser bcrypt.

Ajoutez le middleware `basicAuth` à votre Nginx correspondant au login "ESEO" et au mot de passe "FondementsDesSI".

Pour vérifier que votre configuration fonctionne grâce à la commande curl, accédez à l'URL de votre service depuis un navigateur : une fenêtre de connexion doit apparaître. Si vous entrez des credentials incorrects, le serveur doit renvoyer une erreur `401 Unauthorized`. 
