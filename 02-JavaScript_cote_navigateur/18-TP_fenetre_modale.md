# TP : Fenêtre Modale

Objectif : Créer une boîte de dialogue qui se superpose au contenu (overlay) et peut être fermée.

## HTML

```html
<button id=""open-modal"">Ouvrir la modale</button>

<div id=""modal"" class=""modal hidden"">
    <div class=""modal-content"">
        <span id=""close-modal"" class=""close"">&times;</span>
        <p>Ceci est une fenêtre modale !</p>
    </div>
</div>
```

## CSS

```css
.hidden { display: none; }
.modal {
    position: fixed; top: 0; left: 0; width: 100%; height: 100%;
    background-color: rgba(0,0,0,0.5); /* Fond semi-transparent */
    display: flex; justify-content: center; align-items: center;
}
.modal-content {
    background: white; padding: 20px; border-radius: 5px;
}
```

## JavaScript

```javascript
const modal = document.getElementById('modal');
const openBtn = document.getElementById('open-modal');
const closeBtn = document.getElementById('close-modal');

// Ouvrir
openBtn.addEventListener('click', () => {
    modal.classList.remove('hidden');
});

// Fermer au clic sur la croix
closeBtn.addEventListener('click', () => {
    modal.classList.add('hidden');
});

// Fermer au clic en dehors du contenu (sur l'overlay)
modal.addEventListener('click', (e) => {
    if (e.target === modal) {
        modal.classList.add('hidden');
    }
});

// Fermer avec la touche Echap
document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape' && !modal.classList.contains('hidden')) {
        modal.classList.add('hidden');
    }
});
```
