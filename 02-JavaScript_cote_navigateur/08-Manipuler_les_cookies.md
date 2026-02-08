# Manipuler les cookies

Les cookies sont de petits fichiers stockés par le navigateur, souvent utilisés pour l'authentification ou le suivi. Ils sont envoyés au serveur à chaque requête HTTP.

## Lire les cookies (`document.cookie`)
L'API native est assez pauvre. Elle retourne une seule chaine contenant tous les cookies séparés par `; `.

```javascript
console.log(document.cookie); // "user=Alice; trackingId=12345"
```

## Écrire un cookie
On affecte une chaine à `document.cookie`. Cela *ajoute* le cookie, ça n'écrase pas les autres.

```javascript
document.cookie = "username=Bob";
```

### Options (Expires, Path, Secure...)

```javascript
// Cookie qui expire dans 1 jour
const date = new Date();
date.setTime(date.getTime() + (24 * 60 * 60 * 1000));
const expires = "expires=" + date.toUTCString();

document.cookie = "token=abcde; " + expires + "; path=/; Secure; SameSite=Strict";
```

## Supprimer un cookie
Pour supprimer, il faut définir sa date d'expiration dans le passé.

```javascript
document.cookie = "username=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/;";
```

## Bibliothèque recommandée
Manipuler `document.cookie` à la main est pénible. Utilisez souvent une petite fonction utilitaire ou une lib comme `js-cookie`.
