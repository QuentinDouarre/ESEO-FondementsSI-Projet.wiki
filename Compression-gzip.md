La compression gzip est un mécanisme qui réduit la taille des réponses HTTP envoyées par le serveur au navigateur. Le serveur compresse les données avant de les envoyer, et le navigateur les décompresse à la réception. Cela permet de réduire la bande passante consommée et d'accélérer le chargement des pages.

Activez la compression gzip sur votre service Nginx via le middleware `compress` de Traefik.

Pour vérifier que la compression fonctionne, trouvez comment activer la compression gzip avec curl et comment afficher le nombre d'octets transmis. Vous pourrez ainsi comparer avec et sans compression gzip.