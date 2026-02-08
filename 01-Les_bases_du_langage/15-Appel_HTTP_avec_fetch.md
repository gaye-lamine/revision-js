# Appel HTTP avec fetch()

`fetch()` est l'API moderne intégrée au navigateur pour faire des requêtes HTTP (récupérer des données depuis une API, envoyer des formulaires, etc.).

## Requête GET (Récupérer des données)

`fetch` retourne une Promesse qui se résout avec la réponse brute ("Response object"). Il faut ensuite convertir cette réponse (souvent en JSON).

```javascript
fetch('https://jsonplaceholder.typicode.com/posts/1')
    .then(response => {
        if (!response.ok) {
            throw new Error(`Erreur HTTP : ${response.status}`);
        }
        return response.json(); // Convertit le corps de la réponse en JSON
    })
    .then(data => {
        console.log("Titre du post :", data.title);
    })
    .catch(error => {
        console.error("Erreur fetch :", error);
    });
```

## Avec `async` / `await` (La méthode recommandée)

```javascript
async function getPost() {
    try {
        const response = await fetch('https://jsonplaceholder.typicode.com/posts/1');
        
        if (!response.ok) {
            throw new Error(`Erreur HTTP : ${response.status}`);
        }

        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.error("Impossible de récupérer le post :", error);
    }
}

getPost();
```

## Requête POST (Envoyer des données)

Il faut passer un deuxième argument (options) à `fetch`.

```javascript
async function createPost() {
    const nouveauPost = {
        title: 'Mon super article',
        body: 'Ceci est le contenu.',
        userId: 1,
    };

    try {
        const response = await fetch('https://jsonplaceholder.typicode.com/posts', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json', // Indique qu'on envoie du JSON
            },
            body: JSON.stringify(nouveauPost), // Convertit l'objet JS en chaîne JSON
        });

        const data = await response.json();
        console.log("Post créé avec succès :", data);
    } catch (error) {
        console.error("Erreur création :", error);
    }
}
```
