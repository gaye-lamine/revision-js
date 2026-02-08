# TP : Système de commentaire

Objectif : Créer un formulaire pour poster des commentaires et les afficher dynamiquement.

## HTML

```html
<div id="comments-container">
    <!-- Les commentaires s'afficheront ici -->
</div>

<form id="comment-form">
    <input type="text" id="username" placeholder="Votre nom" required>
    <textarea id="comment-text" placeholder="Votre message" required></textarea>
    <button type="submit">Envoyer</button>
</form>
```

## JavaScript

```javascript
const form = document.getElementById('comment-form');
const container = document.getElementById('comments-container');

form.addEventListener('submit', (e) => {
    e.preventDefault();

    // Récupérer les valeurs
    const username = document.getElementById('username').value;
    const text = document.getElementById('comment-text').value;

    // Créer le HTML du commentaire
    const commentDiv = document.createElement('div');
    commentDiv.classList.add('comment'); // CSS à faire
    
    // Sécuriser les entrées (protection XSS basique)
    // En utilisant innerText, on évite l'injection de HTML malveillant
    const title = document.createElement('strong');
    title.innerText = username;
    
    const p = document.createElement('p');
    p.innerText = text;

    commentDiv.appendChild(title);
    commentDiv.appendChild(p);

    // Ajouter au début de la liste
    container.prepend(commentDiv);

    // Reset formulaire
    form.reset();
});
```
