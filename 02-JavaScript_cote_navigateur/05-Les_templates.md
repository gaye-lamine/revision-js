# Les Templates HTML (`<template>`)

La balise `<template>` permet de définir du HTML qui ne s'affiche pas au chargement de la page, mais qui peut être cloné et inséré via JavaScript. C'est plus propre que de créer des éléments un par un avec `createElement`.

## Exemple HTML

```html
<template id="card-template">
    <div class="card">
        <h2 class="card-title"></h2>
        <p class="card-content"></p>
        <button class="card-btn">Voir plus</button>
    </div>
</template>

<div id="container"></div>
```

## Exemple JS

```javascript
const template = document.querySelector('#card-template');
const container = document.querySelector('#container');

function createCard(title, content) {
    // Clone le contenu du template (true pour cloner les enfants aussi)
    const clone = template.content.cloneNode(true);

    // Remplir les données dans le clone
    clone.querySelector('.card-title').innerText = title;
    clone.querySelector('.card-content').innerText = content;
    
    // Ajouter un événement au bouton (optionnel)
    clone.querySelector('.card-btn').addEventListener('click', () => {
        alert(`Titre : ${title}`);
    });

    // Ajouter au DOM
    container.appendChild(clone);
}

createCard("Premier Article", "Ceci est le contenu...");
createCard("Deuxième Article", "Encore du contenu...");
```

## Avantages
*   Séparation claire du HTML (structure) et du JS (logique).
*   Plus performant que `innerHTML`.
*   Plus simple à maintenir que `createElement` imbriqués.
