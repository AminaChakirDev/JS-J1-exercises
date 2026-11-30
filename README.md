# J1 · Exercices

👤 En autonomie ou 👥 en groupe

Les exercices sont classés du plus simple au plus difficile. Fais-les dans l'ordre. Les exercices ⭐ sont des bonus : ne t'y attaque que si tu as terminé les autres.

## Mise en place

1. Crée un dossier `j1-exercices`.
2. Pour chaque exercice, crée un fichier `exercice-01.js`, `exercice-02.js`, etc.
3. Pour exécuter un exercice, ouvre le terminal de VSCode dans le dossier `j1-exercices` et lance `node` suivi du nom du fichier :

   ```bash
   node exercice-01.js
   ```

   Le résultat de tes `console.log` s'affiche directement dans le terminal.

---

## Exercice 1 : le profil mal rangé

Ce code contient des erreurs et des noms de variables peu clairs. Copie-le dans `exercice-01.js`, puis corrige-le :

- ajoute le mot-clé manquant (`let` ou `const`) sur chaque déclaration ;
- renomme chaque variable avec un nom explicite en camelCase.

```javascript
const name = "David";
lastname = "Bruno";

let z = "Salut, je suis David Bruno, de San Francisco. J'aime cuisiner et rencontrer de nouvelles personnes."; // biographie de David

1img = "https://randomuser.me/api/portraits/men/77.jpg"; // photo de profil de David

l = "San Francisco"; // à toi de deviner ce que ça représente

followers = 109;
following = 200;
```

Ensuite, David suit un compte de plus : augmente le nombre de comptes suivis de 1.

**Critères de validation**

- [ ] Le code s'exécute sans erreur.
- [ ] Les noms de variables sont clairs et en camelCase.
- [ ] `following` a été augmenté sans réécrire la valeur à la main.

---

## Exercice 2 : le détective des types

Copie ce code dans `exercice-02.js`. **Avant de l'exécuter**, écris en commentaire, à côté de chaque ligne, le résultat que tu attends. Ensuite seulement, exécute-le et compare.

```javascript
console.log(typeof 42);
console.log(typeof "42");
console.log(typeof 4.2);
console.log(typeof true);
console.log(typeof "false");
console.log(typeof undefined);
console.log(typeof null);
console.log(typeof [1, 2, 3]);
console.log(typeof { name: "Bob" });
console.log(typeof console.log);

let mystery;
console.log(typeof mystery);
```

Puis réponds en commentaire :

1. Pourquoi `typeof "42"` ne vaut-il pas `"number"` ?
2. Quel résultat t'a surpris ? Cherche pourquoi sur MDN.
3. Quelle est la différence entre `undefined` et `null` ?

**Critères de validation**

- [ ] Chaque ligne est accompagnée de ta prédiction.
- [ ] Les trois questions ont une réponse.

---

## Exercice 3 : les signes du zodiaque

Copie ce code dans `exercice-03.js`. Ajoute ton code aux endroits indiqués `✒️` pour que **tous** les tests affichent `Bonne réponse ✅`.

⚠️ Ne modifie pas les `console.log` de test.

```javascript
const aries = "♈";
const taurus = "♉";
const gemini = "♊";
const cancer = "♋";
const leo = "♌";
const virgo = "♍";
const libra = "♎";
const scorpio = "♏";
const sagittarius = "♐";
const capricorn = "♑";
const aquarius = "♒";
const pisces = "♓";

// Les 12 signes sont rangés par élément (Feu, Terre, Air, Eau)... avec quelques erreurs !
const fireSigns = [aries, leo];
const earthSigns = [taurus, virgo, capricorn, sagittarius];
const airSigns = [pisces, gemini, libra, aquarius];
const waterSigns = [scorpio, pisces];

/* 🏁 1. Le Sagittaire manque dans les signes de Feu :
   ajoute-le à la FIN du tableau fireSigns. */

// ✒️ Écris ton code ici

console.log(fireSigns[fireSigns.length - 1] === "♐" ? "Bonne réponse ✅" : "Mauvaise réponse ❌");

/* 🏁 2. Le Sagittaire n'est pas un signe de Terre :
   retire le DERNIER élément du tableau earthSigns. */

// ✒️ Écris ton code ici

console.log(earthSigns[earthSigns.length - 1] !== "♐" ? "Bonne réponse ✅" : "Mauvaise réponse ❌");

/* 🏁 3. Les Poissons ne sont pas un signe d'Air :
   retire le PREMIER élément du tableau airSigns. */

// ✒️ Écris ton code ici

console.log(airSigns[0] !== "♓" ? "Bonne réponse ✅" : "Mauvaise réponse ❌");

/* 🏁 4. Le Cancer manque dans les signes d'Eau :
   ajoute-le au DÉBUT du tableau waterSigns. */

// ✒️ Écris ton code ici

console.log(waterSigns[0] === "♋" ? "Bonne réponse ✅" : "Mauvaise réponse ❌");

/* 🏁 5. Combien y a-t-il de signes au total dans les 4 tableaux ?
   Calcule-le avec la propriété length (pas à la main !). */

// ✒️ Écris ton code ici : stocke le résultat dans une constante totalSigns

console.log(totalSigns === 12 ? "Bonne réponse ✅" : "Mauvaise réponse ❌");
```

**Critères de validation**

- [ ] La console n'affiche aucun `Mauvaise réponse ❌`.
- [ ] Les `console.log` de test n'ont pas été modifiés.

---

## Exercice 4 : Billy le chat

Dans `exercice-04.js` :

1. Crée un objet `billyTheCat` avec :
   - une propriété `name` ;
   - une propriété `color` ;
   - une propriété `favouriteFoods` (un tableau d'au moins 3 aliments) ;
   - une propriété `isHungry` qui vaut `true` ;
   - une propriété `age`.
2. Affiche le deuxième aliment préféré de Billy.
3. Billy vient de manger : passe `isHungry` à `false`.
4. Billy a un nouvel aliment préféré : ajoute-le à la fin de `favouriteFoods`.
5. Ajoute une propriété `owner` avec ton prénom.
6. Billy a vieilli : augmente son âge de 1.
7. Affiche l'objet complet et vérifie que toutes tes modifications sont visibles.

Question en commentaire : `billyTheCat` est déclaré avec `const`, et pourtant tu as pu modifier ses propriétés. Pourquoi ? Qu'est-ce qui provoquerait une erreur ?

**Critères de validation**

- [ ] Toutes les modifications sont visibles dans l'objet affiché.
- [ ] La question sur `const` a une réponse.

---

## Exercice 5 : la petite bibliothèque

Dans `exercice-05.js`, crée un tableau `books` qui contient **3 objets**. Chaque objet représente un livre avec les propriétés `title`, `author` et `year`.

1. Affiche le titre du premier livre.
2. Affiche l'auteur du dernier livre (utilise `length`).
3. Ajoute un quatrième livre à la fin du tableau.
4. Affiche le nombre de livres dans la bibliothèque.
5. Modifie l'année du deuxième livre.

**Critères de validation**

- [ ] `books` est un tableau d'objets.
- [ ] Les accès aux éléments utilisent les index et `length`, pas de valeur écrite en dur.

---

## Exercice 6 : mes premières fonctions

Dans `exercice-06.js` :

1. Crée une fonction `sayHello` qui prend un prénom en paramètre et **retourne** `"Bonjour <prénom> !"`. Appelle-la et affiche le résultat.
2. Crée une fonction `describeBook` qui prend un objet livre (celui de l'exercice 5) en paramètre et **retourne** une phrase du type `"Les Misérables, écrit par Victor Hugo en 1862"`. Appelle-la avec chacun de tes livres.
3. Crée une fonction `getLastItem` qui prend un tableau en paramètre et **retourne** son dernier élément. Teste-la avec le tableau `books`, puis avec un tableau de nombres.

**Critères de validation**

- [ ] Les 3 fonctions utilisent `return`.
- [ ] Chaque fonction est appelée au moins deux fois avec des arguments différents.

---

## Exercice 7 : `console.log` ou `return` ? Prédis !

Copie ce code dans `exercice-07.js`. Pour chaque `console.log` marqué `👉`, **écris en commentaire ce que tu penses voir s'afficher** avant d'exécuter le code.

```javascript
function double(number) {
  return number * 2;
}

function showDouble(number) {
  console.log(number * 2);
}

function doubleThenLog(number) {
  return number * 2;
  console.log("Coucou !");
}

const a = double(5);
const b = showDouble(5);
const c = doubleThenLog(5);

console.log(a); // 👉
console.log(b); // 👉
console.log(c); // 👉
console.log(double(double(3))); // 👉
```

Puis explique en commentaire :

1. Combien de fois le nombre `10` s'affiche-t-il au total, et pourquoi ?
2. Pourquoi `"Coucou !"` ne s'affiche-t-il jamais ?
3. Pourquoi ne peut-on pas écrire `showDouble(showDouble(3))` ?

**Critères de validation**

- [ ] Chaque `👉` est accompagné de ta prédiction.
- [ ] Les trois questions ont une réponse.

---

## ⭐ Exercice 8 : le message mystère

Pour cet exercice, tu vas utiliser des méthodes de tableaux qui n'ont pas été vues en cours. Cherche leur fonctionnement dans la documentation MDN :

- [`split`](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/String/split)
- [`slice`](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [`splice`](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [`reverse`](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/reverse)
- [`join`](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/join)

Copie ce code dans `exercice-08.js` et remplace chaque ligne `TODO` :

```javascript
const mysteriousString = "@x)zqh?zkzq!!q! snoitaz@iciléfmq!zhmz)zmzx%!xh%whk";
console.log("étape 0 : ", mysteriousString);

// Étape 1 : transforme la chaîne en tableau, chaque caractère devient un élément
// (le séparateur est une chaîne vide).
const step1 = mysteriousString; // TODO : modifie cette ligne
console.log("étape 1 : ", step1);

// Étape 2 : extrais un sous-tableau qui va du 15e élément (inclus) au 31e élément (exclu).
// Attention : les index commencent à 0 !
const step2 = step1; // TODO : modifie cette ligne
console.log("étape 2 : ", step2);

// Étape 3 : à partir de l'index 8, remplace 2 éléments par un seul : la lettre "t".
const step3 = step2.slice(); // on fait une copie
// TODO : appelle splice sur step3 avec les bons arguments
console.log("étape 3 : ", step3);

// Étape 4 : inverse l'ordre des éléments.
const step4 = step3; // TODO : modifie cette ligne
console.log("étape 4 : ", step4);

// Étape 5 : retransforme le tableau en chaîne (le séparateur est une chaîne vide).
const step5 = step4; // TODO : modifie cette ligne
console.log("étape 5 : ", step5);
```

**Critères de validation**

- [ ] Chaque étape utilise la méthode demandée.
- [ ] Les `console.log` n'ont pas été modifiés.
- [ ] Le message final a du sens.
