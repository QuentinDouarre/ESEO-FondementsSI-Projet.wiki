À l'instar de votre travail lors de la séance 6, dans cette partie vous devez créer votre propre image exécutant une application écrite en Javascript et s'exécutant grâce à NodeJS.

> [!NOTE]  
> Tout comme Python, le langage Javascript est un langage interprété et non compilé. Il est donc nécessaire d'utiliser un programme externe appelé interpréteur pour exécuter le code.  

Pour rappel, la création des images Docker se fait grâce à un fichier Dockerfile et se construit grâce à la commande `docker build -t <NOM DE L'IMAGE> .`.  
Dans votre fichier Dockerfile, vous aurez besoin des instructions `FROM`, `COPY`, `WORKDIR`, `RUN`, `EXPOSE` et `CMD`.  
Durant l'écriture de votre fichier Dockerfile, dans l'instruction `FROM`, je souhaite que vous vous basiez sur les Docker Hardened Images : `dhi.io/node:25`  
L'installation des dépendances se fait grâce à la commande `npm install`.

Le fichier `index.js` à intégrer dans votre image :

```javascript
const express = require('express')
const app = express()
const port = 80

app.get('/', (req, res) => {
  res.send('Application créée depuis une image personnalisée : Ok')
})

app.listen(port, () => {
  console.log(`Exécution sur le port ${port} du conteneur de l’image personnalisée`)
})
```
 
Le fichier `package.json` nécessaire à l'installation des dépendances Javascript :

```json
{
  "name": "eseo-fondements-si-express",
  "version": "1.1.0",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC",
  "description": "",
  "dependencies": {
    "express": "^5.1.0"
  }
}
```