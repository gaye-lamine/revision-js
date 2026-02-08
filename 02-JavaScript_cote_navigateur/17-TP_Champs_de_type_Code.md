# TP : Champ de saisie Code (OTP)

Objectif : Créer un champ de saisie de type ""Code PIN"" ou ""OTP"" (One Time Password) où chaque chiffre a son propre input, et le focus passe automatiquement au suivant.

## HTML

```html
<div class=""otp-container"">
    <input type=""text"" maxlength=""1"" class=""otp-input"">
    <input type=""text"" maxlength=""1"" class=""otp-input"">
    <input type=""text"" maxlength=""1"" class=""otp-input"">
    <input type=""text"" maxlength=""1"" class=""otp-input"">
</div>
```

## JavaScript

```javascript
const inputs = document.querySelectorAll('.otp-input');

inputs.forEach((input, index) => {
    input.addEventListener('input', (e) => {
        const value = e.target.value;
        
        // Si un chiffre est entré, focus sur le suivant
        if (value.length === 1 && index < inputs.length - 1) {
            inputs[index + 1].focus();
        }
    });

    input.addEventListener('keydown', (e) => {
        // Gérer le Backspace (retour arrière)
        if (e.key === 'Backspace' && input.value === '' && index > 0) {
            inputs[index - 1].focus();
        }
    });
});
```

Cette logique permet une expérience utilisateur fluide lors de la saisie d'un code de vérification.
