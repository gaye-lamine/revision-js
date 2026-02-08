# Notre premier serveur web (Module `http`)

Le module `http` natif de Node.js permet de créer un serveur web sans aucune dépendance.

## Exemple Simple

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
    // req = requête (ce que le client envoie)
    // res = réponse (ce que le serveur renvoie)
    
    console.log("Requête reçue :", req.url);

    res.statusCode = 200; // Code OK
    res.setHeader('Content-Type', 'text/plain'); // Type de contenu
    res.end('Bonjour depuis mon serveur Node !'); // Corps de la réponse
});

server.listen(3000, '127.0.0.1', () => {
    console.log('Serveur démarré sur http://127.0.0.1:3000');
});
```

## Gérer différentes pages (Routing)

```javascript
// ... dans le callback
if (req.url === '/') {
    res.write('Accueil');
} else if (req.url === '/about') {
    res.write('À propos');
} else {
    res.statusCode = 404;
    res.write('Page non trouvée');
}
res.end();
```

Bien que puissant, le module `http` est bas niveau. Pour des vraies applications, on utilise souvent un framework comme **Express** ou **Fastify** pour simplifier le routing.
