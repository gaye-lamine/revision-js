# Process Enfant (Child Process)

Node.js est "single-threaded" (monotâche). Si vous faites un calcul lourd, tout le serveur se bloque.
Le module `child_process` permet de lancer d'autres programmes ou scripts Node en parallèle.

## `exec`

Exécute une commande système (comme dans le terminal).

```javascript
const { exec } = require('child_process');

exec('ls -lh', (error, stdout, stderr) => {
    if (error) {
        console.error(`Erreur: ${error.message}`);
        return;
    }
    if (stderr) {
        console.error(`Erreur stderr: ${stderr}`);
        return;
    }
    console.log(`Résultat:\n${stdout}`);
});
```

## `spawn`

Lance un processus et retourne un flux (Stream). Mieux pour les tâches longues ou qui produisent beaucoup de logs.

```javascript
const { spawn } = require('child_process');

const ls = spawn('ls', ['-lh', '/usr']);

ls.stdout.on('data', (data) => {
    console.log(`stdout: ${data}`);
});

ls.stderr.on('data', (data) => {
    console.error(`stderr: ${data}`);
});

ls.on('close', (code) => {
    console.log(`Processus terminé avec le code ${code}`);
});
```

## Cas d'usage
*   Redimensionner des images avec ImageMagick.
*   Lancer un script Python pour du Machine Learning.
*   Faire des sauvegardes de base de données.
