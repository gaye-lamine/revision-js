# Inspecter son code JavaScript

Le débogage est une compétence essentielle. Voici les outils à votre disposition.

## `console.log` et ses amis

```javascript
console.log("Message standard");
console.error("Message d'erreur (rouge)");
console.warn("Avertissement (jaune)");
console.table([{a:1, b:2}, {a:3, b:4}]); // Affiche un joli tableau
console.time("Timer"); 
// ... code ...
console.timeEnd("Timer"); // Affiche le temps écoulé
```

## Le mot-clé `debugger`

Placer `debugger;` dans le code mettra en pause l'exécution si la console développeur est ouverte.

```javascript
function calcul(a, b) {
    const res = a + b;
    debugger; // Pause ici ! Vous pouvez inspecter 'a', 'b', 'res'
    return res;
}
```

## Les points d'arrêt (Breakpoints)
Dans l'onglet **Sources** de Chrome/Firefox devtools :
1.  Ouvrez votre fichier JS.
2.  Cliquez sur le numéro de ligne.
3.  Rechargez la page.
L'exécution s'arrêtera à cette ligne. Vous pourrez avancer pas à pas (Step over, Step into).

## Inspecter le DOM
Clic droit sur un élément -> "Inspecter".
Dans la console, `$0` fait référence au dernier élément inspecté.
```javascript
$0.style.display = 'none'; // Cache l'élément sélectionné
```
