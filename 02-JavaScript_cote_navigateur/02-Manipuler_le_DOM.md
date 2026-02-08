# Manipuler le DOM

Le DOM (Document Object Model) permet de modifier la structure, le style et le contenu de la page web.

## Sélectionner des éléments

```javascript
// Par ID (Le plus rapide)
const titre = document.getElementById('mon-titre');

// Par sélecteur CSS (Moderne et polyvalent)
const paragraphe = document.querySelector('.description'); // Le premier trouvé
const tousLesLiens = document.querySelectorAll('a'); // Tous les liens (NodeList)
```

## Modifier le contenu

```javascript
const titre = document.querySelector('h1');

// Modifier le texte (sécurisé)
titre.innerText = "Nouveau Titre"; 

// Modifier le HTML (attention aux failles XSS !)
titre.innerHTML = "<span>Nouveau</span> Titre";
```

## Modifier le style

```javascript
const box = document.querySelector('.box');

box.style.backgroundColor = "blue";
box.style.fontSize = "20px"; // CamelCase pour les propriétés CSS (font-size -> fontSize)
box.style.display = "none";  // Cache l'élément
```

## Modifier les classes CSS (Recommandé)
Plutôt que de modifier le style directement, on ajoute/enlève des classes.

```javascript
const bouton = document.querySelector('button');

bouton.classList.add('active'); // Ajoute la classe .active
bouton.classList.remove('disabled'); // Retire la classe .disabled
bouton.classList.toggle('dark-mode'); // Ajoute si absent, retire si présent
```

## Modifier les attributs

```javascript
const img = document.querySelector('img');

img.setAttribute('src', 'image2.jpg'); // Change l'image source
console.log(img.getAttribute('alt'));  // Lit l'attribut alt
img.removeAttribute('title');          // Supprime l'attribut title
```

## Créer et ajouter des éléments

```javascript
// 1. Créer l'élément
const nouvElem = document.createElement('div');
nouvElem.innerText = "Je suis nouveau ici !";

// 2. L'ajouter au DOM
document.body.appendChild(nouvElem); // Ajoute à la fin du body
// ou
document.querySelector('#container').prepend(nouvElem); // Ajoute au début du container
```
