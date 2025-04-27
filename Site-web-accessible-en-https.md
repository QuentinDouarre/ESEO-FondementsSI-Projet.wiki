Comme vous le savez sûrement déjà, il est important de sécuriser l'échange de données entre 2 systèmes grâce au chiffrement. Pour cela, la méthode utilisée dans le cadre d'un site web est le passage du protocole HTTP au protocole HTTP**S**.

Le protocole HTTPS nécessite un certificat signé par une autorité de certification pour fonctionner. Je ne détaillerai pas ici les mécanismes mis en jeu dans la création du canal sécurisé, nous en avons déjà parlé durant une séance précédente (si vous souhaitez plus d'informations, vous pouvez vous reférer à ce [lien](https://howhttps.works/))

L'autorité de certificat la plus connu proposant de signer des certificats gratuitement est [Let's Encrypt](https://letsencrypt.org/fr/). 
Dans notre cas, nous ne pouvons pas utiliser Let's Encrypt car nos sites ne sont pas accessibles depuis internet. Nous allons nous baser sur [Traefik.me](https://traefik.me/) qui est un service spécifiquement créé pour mettre en place du HTTPS dans un cadre local car il se base sur des entrées DNS vers des IP locales. **⚠️ L'utilisation du certificat de Traefik.me ne doit jamais être faite lorsque l'application est accessible sur internet (la clé privée étant connue), Traefik.me ne doit être utilisé qu'à des fins de tests ⚠️**

Dans votre fichier docker-compose.yml, faites en sorte que le service traefik expose le port 443 (port par défaut du HTTPS) et ajoutez les labels nécessaires au service traefik.

Pour vous aider, vous pouvez utiliser de la documentation de Traefik ainsi que cet article de blog : [https://yoandev.co/du-https-en-local-avec-docker-traefik-traefik-me-et-lets-encrypt#mise-en-place-de-traefik](https://yoandev.co/du-https-en-local-avec-docker-traefik-traefik-me-et-lets-encrypt#mise-en-place-de-traefik)

Pour vérifier que cela fonctionne, vous pouvez utiliser la commande `curl -k https://...` sur votre machine virtuelle. Si vous avez fait un port forwarding entre votre PC et la machine virtuelle grâce à VirtualBox, vous aurez un message d'avertissement de votre navigateur que vous devrez passer.