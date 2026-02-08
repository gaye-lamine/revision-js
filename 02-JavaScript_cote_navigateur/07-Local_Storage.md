# Local Storage

Le `localStorage` permet de stocker des données dans le navigateur de l'utilisateur. Ces données persistent même après fermeture du navigateur.

## Caractéristiques
*   Stockage clé/valeur (string uniquement).
*   ~5 Mo de stockage par domaine.
*   Synchrone (bloque l'exécution si énorme quantité de données, mais rare).
*   Pas envoyé au serveur (contrairement aux cookies).

## Méthodes principales

```javascript
// Stocker une donnée
localStorage.setItem('username', 'Alice');

// Lire une donnée
const user = localStorage.getItem('username');
console.log(user); // "Alice"

// Supprimer une donnée
localStorage.removeItem('username');

// Tout vider
localStorage.clear();
```

## Stocker des objets (JSON)
Comme `localStorage` ne stocke que des chaînes, il faut convertir les objets avec `JSON.stringify` et `JSON.parse`.

```javascript
const prefs = {
    theme: 'dark',
    notifications: true
};

// Sauvegarder
localStorage.setItem('preferences', JSON.stringify(prefs));

// Récupérer
const savedPrefs = localStorage.getItem('preferences');
if (savedPrefs) {
    const obj = JSON.parse(savedPrefs);
    console.log(obj.theme); // "dark"
}
```

## `sessionStorage`
Fonctionne exactement pareil, mais les données sont perdues **dès la fermeture de l'onglet**.
