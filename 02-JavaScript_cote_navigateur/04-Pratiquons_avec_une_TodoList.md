# Pratiquons avec une TodoList

Créons une petite liste de tâches interactive.

## HTML de base

```html
<form id="todo-form">
    <input type="text" id="todo-input" placeholder="Ajouter une tâche" required>
    <button type="submit">Ajouter</button>
</form>
<ul id="todo-list"></ul>
```

## JavaScript

```javascript
// Sélections
const form = document.querySelector('#todo-form');
const input = document.querySelector('#todo-input');
const list = document.querySelector('#todo-list');

// Écouteur sur la soumission du formulaire
form.addEventListener('submit', (e) => {
    e.preventDefault(); // Empêche rechargement

    const taskText = input.value;
    if (taskText.trim() === '') return; // Pas de tâche vide

    addTask(taskText);
    input.value = ''; // Vider le champ
    input.focus(); // Remettre le focus
});

function addTask(text) {
    // Créer le <li>
    const li = document.createElement('li');
    li.innerText = text;

    // Ajouter bouton supprimer
    const deleteBtn = document.createElement('button');
    deleteBtn.innerText = '❌';
    deleteBtn.style.marginLeft = '10px';
    
    // Écouteur sur le bouton supprimer
    deleteBtn.addEventListener('click', () => {
        li.remove(); // Supprime l'élément du DOM
    });

    li.appendChild(deleteBtn);

    // Marquer comme fait au clic sur le texte
    li.addEventListener('click', (e) => {
        if (e.target !== deleteBtn) { // Évite conflit avec bouton suppr
             li.classList.toggle('completed'); // CSS: .completed { text-decoration: line-through; }
        }
    });

    // Ajouter à la liste
    list.appendChild(li);
}
```
