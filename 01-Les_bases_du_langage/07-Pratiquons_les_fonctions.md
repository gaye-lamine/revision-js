# Pratiquons les fonctions

## Exercice 1 : Palindrome
Créer une fonction qui renvoie `true` si un mot est un palindrome (se lit pareil dans les deux sens).

```javascript
const isPalindrome = (str) => {
    // Nettoyage (minuscule, retirer espaces) pour aller plus loin
    const cleanStr = str.toLowerCase();
    const reversed = cleanStr.split('').reverse().join('');
    return cleanStr === reversed;
}

console.log(isPalindrome("kayak")); // true
console.log(isPalindrome("bonjour")); // false
```

## Exercice 2 : Calculer la moyenne
Créer une fonction qui prend un tableau de notes et renvoie la moyenne.

```javascript
const notes = [12, 15, 8, 19];

const moyenne = (notes) => {
    if (notes.length === 0) return 0;
    
    let somme = 0;
    for (const note of notes) {
        somme += note;
    }
    return somme / notes.length;
}

console.log(moyenne(notes)); // 13.5
```

## Exercice 3 : Filtrer les pairs
Créer une fonction qui prend un tableau de nombres et ne renvoie que les nombres pairs.

```javascript
const nombres = [1, 2, 3, 4, 5, 6];

const filtrerPairs = (tab) => {
    const result = [];
    for (const n of tab) {
        if (n % 2 === 0) {
            result.push(n);
        }
    }
    return result;
}

// Version moderne avec .filter()
const filtrerPairsModerne = (tab) => tab.filter(n => n % 2 === 0);
```
