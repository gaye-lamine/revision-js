# Les Streams

Quand on manipule de très gros fichiers (ex: une vidéo de 2Go), on ne peut pas tout charger en mémoire avec `fs.readFile`. La RAM exploserait.
Les **Streams** permettent de lire/écrire les données morceau par morceau (chunk by chunk).

## Analogie
*   `readFile` : C'est comme remplir un seau d'eau et attendre qu'il soit plein pour le transporter.
*   `Stream` : C'est comme utiliser un tuyau d'arrosage. L'eau coule en continu.

## Exemple : Copier un fichier

```javascript
const fs = require('fs');

const readStream = fs.createReadStream('gros-fichier.mp4');
const writeStream = fs.createWriteStream('copie.mp4');

// Méthode manuelle (événements)
readStream.on('data', (chunk) => {
    console.log(`Reçu ${chunk.length} octets`);
    writeStream.write(chunk);
});

readStream.on('end', () => {
    console.log("Copie terminée !");
    writeStream.end();
});

// Méthode simplifiée (Pipe)
// Connecte le tuyau de lecture au tuyau d'écriture
readStream.pipe(writeStream);
```

C'est la base de la performance de Node.js pour les réseaux et les fichiers.
