## Instructions :

Créez un nouveau fichier dans votre projet, nommez-le `exercices.ts`.

Observez les erreurs (les lignes rouges) directement dans VS Code.

Commentez votre code erroné (avec `//`)

## L'inférence et les erreurs de type

**But** : Comprendre que TypeScript devine (infère) un type et le "verrouille".

Copiez ce code dans votre fichier exercices.ts.

```typescript
// --- Exercice 1 ---

// TypeScript voit "Pikachu" et en déduit que 'pokemon' est de type 'string'
let pokemon = "Pikachu";

// Que se passe-t-il si on essaie de mettre un nombre ?
pokemon = 10; // <-- ERREUR !

// ---

// Ici, on est explicite : 'niveau' DOIT être un nombre.
let niveau: number = 1;

// Que se passe-t-il si on essaie de mettre un string ?
niveau = "un"; // <-- ERREUR !

// ---

// TypeScript voit 'true' et en déduit que 'estCapture' est de type 'boolean'
let estCapture = true;

// Que se passe-t-il si on essaie de mettre un nombre ?
estCapture = 0; // <-- ERREUR ! (Même si 0 = false en JS, ce ne sont pas les mêmes types)
```

## À faire :

Survolez les mots soulignés en rouge (`pokemon`,  `niveau`, `estCapture`) avec votre souris.

**Lisez le message d'erreur** que VS Code vous donne. C'est la compétence n°1 en TypeScript. (Ex: "Type 'number' is not assignable to type 'string'.")

Commentez les 3 lignes qui provoquent des erreurs pour pouvoir continuer.