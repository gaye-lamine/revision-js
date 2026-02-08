# L'objet Date

L'objet `Date` permet de manipuler les dates et les heures.

## Création

```javascript
const maintenant = new Date(); // Date et heure actuelles
console.log(maintenant);

const datePrecise = new Date(2023, 11, 25); // 25 Décembre 2023 (Mois commence à 0 !)
// Attention : Janvier = 0, Février = 1, ..., Décembre = 11

const depuisString = new Date("2023-12-25");
const depuisTimestamp = new Date(1703462400000); // Millisecondes depuis 1er Jan 1970
```

## Méthodes "Get" (Lire)

```javascript
const d = new Date();

console.log(d.getFullYear()); // Année (ex: 2023)
console.log(d.getMonth());    // Mois (0-11)
console.log(d.getDate());     // Jour du mois (1-31)
console.log(d.getDay());      // Jour de la semaine (0=Dimanche, 1=Lundi...)
console.log(d.getHours());    // Heures
console.log(d.getMinutes());  // Minutes
console.log(d.getTime());     // Timestamp (ms depuis 1970)
```

## Méthodes "Set" (Écrire)

```javascript
const d = new Date();
d.setFullYear(2025);
d.setMonth(0); // Janvier
```

## Formater une date (`Intl.DateTimeFormat`)

L'API moderne pour formater les dates selon la locale.

```javascript
const d = new Date();
const options = { 
    weekday: 'long', 
    year: 'numeric', 
    month: 'long', 
    day: 'numeric' 
};

console.log(d.toLocaleDateString('fr-FR', options)); 
// "jeudi 20 décembre 2023" (par exemple)

console.log(d.toLocaleTimeString('fr-FR'));
// "14:30:15"
```
