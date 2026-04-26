Vos 2 applications web sont exposées sur des ports distincts. Pourtant, lorsque vous allez sur un site web quelconque, vous ne définissez pas de port dans l'URL. Il est préférable de ne pas exposer une application web sur un port autre que celui par défaut des protocoles HTTP et HTTPS afin de ne pas perdre les utilisateurs.

Dans votre fichier docker-compose.yml, supprimez l'exposition des ports puis ajoutez des labels à vos services pour qu'ils soient accessibles sur un chemin distinct.  
Le service srv-nginx doit être accessible sur les chemins commençant par `/nginx/` et le service srv-httpd sur les chemins commençant par `/httpd/`.  

Documentation de Traefik : https://doc.traefik.io/traefik/routing/routers/#path-pathprefix-and-pathregexp  