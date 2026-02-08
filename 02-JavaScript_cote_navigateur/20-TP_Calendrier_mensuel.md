# TP : Calendrier Mensuel

Objectif : Générer un calendrier pour un mois donné. C'est un exercice de manipulation de Date et de boucles.

## Logique
1.  Savoir quel jour de la semaine tombe le 1er du mois (pour les cases vides au début).
2.  Savoir combien de jours dans le mois (28, 29, 30, 31).

## JavaScript

```javascript
const date = new Date();
const year = date.getFullYear();
const month = date.getMonth(); // 0 = Janvier

// Nombre de jours dans le mois (astuce: jour 0 du mois suivant = jour le dernier jour du mois actuel)
const daysInMonth = new Date(year, month + 1, 0).getDate();

// Jour de la semaine du 1er (0 = Dimanche, 1 = Lundi...)
let firstDay = new Date(year, month, 1).getDay();
// Ajustement pour commencer Lundi (facultatif selon locale)
// Si firstDay == 0 (Dimanche), on peut le mettre à 7 pour simplifier si Lundi = 1

console.log(`Mois : ${month + 1}, Année : ${year}`);
console.log(`Jours : ${daysInMonth}, Commence le : ${firstDay}`);

// Générer les cases
const calendarContainer = document.getElementById('calendar');

// Cases vides avant le 1er (si firstDay > 1 pour Lundi)
// ...

// Boucle des jours
for (let i = 1; i <= daysInMonth; i++) {
    const dayDiv = document.createElement('div');
    dayDiv.innerText = i;
    dayDiv.classList.add('day');
    
    // Marquer aujourd'hui
    if (i === date.getDate()) {
        dayDiv.classList.add('today');
    }
    
    calendarContainer.appendChild(dayDiv);
}
```
