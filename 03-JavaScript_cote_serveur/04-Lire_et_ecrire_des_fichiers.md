# Lire et écrire des fichiers (Module `fs`)

Le module `fs` (File System) est au cœur de Node.js.

## Version asynchrone (Callback) - L'ancienne méthode

```javascript
const fs = require('fs');

fs.readFile('mon-fichier.txt', 'utf8', (err, data) => {
    if (err) {
        console.error("Erreur de lecture", err);
        return;
    }
    console.log("Contenu :", data);
});
```

## Version asynchrone (Promises) - La méthode moderne

Depuis Node.js récent, on utilise `fs/promises`.

```javascript
const fs = require('fs/promises'); // ou import fs from 'node:fs/promises';

async function lireFichier() {
    try {
        const contenu = await fs.readFile('mon-fichier.txt', 'utf8');
        console.log(contenu);
    } catch (err) {
        console.error("Erreur :", err);
    }
}

async function ecrireFichier() {
    try {
        await fs.writeFile('resultat.txt', 'Bonjour Monde !');
        console.log("Fichier créé !");
    } catch (err) {
        console.error(err);
    }
}
```

## Version synchrone (`readFileSync`)
Bloque l'exécution du programme. À utiliser seulement au démarrage de l'app (ex: lire une config), jamais quand le serveur tourne.

```javascript
const fs = require('fs');
const data = fs.readFileSync('config.json', 'utf8');
```
