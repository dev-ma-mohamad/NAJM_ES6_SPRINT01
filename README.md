# REDEM.MA — JavaScript ES6 — SPRINT 01

Bienvenue dans le projet **REDEM.MA — JavaScript ES6**. Ce dossier regroupe une série de 14 exercices pratiques conçus pour découvrir et utiliser les principales fonctionnalités modernes de JavaScript (ES6 et versions suivantes).

## Présentation du projet

L'objectif de ce sprint est de comprendre comment écrire un code JavaScript plus clair, plus court et plus facile à maintenir. Chaque exercice présente une notion précise et permet de l'observer à travers un exemple simple exécuté dans le navigateur.

Les exercices sont organisés dans des dossiers séparés. Chaque dossier contient généralement une page HTML et un fichier JavaScript associé. L'exercice consacré aux modules contient plusieurs fichiers JavaScript afin de montrer comment partager du code entre différents modules.

## Objectifs pédagogiques

À la fin de ce parcours, vous aurez pratiqué :

- la déclaration des variables avec `let` et `const` ;
- l'utilisation des chaînes de caractères avec les Template Literals ;
- l'écriture des fonctions fléchées (Arrow Functions) ;
- les paramètres par défaut (Default Parameters) ;
- la déstructuration des objets et des tableaux (Destructuring) ;
- la copie et la combinaison de valeurs avec le Spread Operator ;
- la récupération de plusieurs arguments avec les Rest Parameters ;
- le parcours des collections avec `for...of` ;
- la recherche d'un élément avec `find()` ;
- la transformation et le filtrage des tableaux avec `map()` et `filter()` ;
- les propriétés et méthodes raccourcies (Shorthand) ;
- la création et l'utilisation des classes ;
- l'importation et l'exportation avec les modules JavaScript.

## Contenu des exercices

| Exercice | Sujet |
|---|---|
| EX 01 | Variables — `let` et `const` |
| EX 02 | Template Literals |
| EX 03 | Arrow Functions |
| EX 04 | Default Parameters |
| EX 05 | Object Destructuring |
| EX 06 | Array Destructuring |
| EX 07 | Spread Operator |
| EX 08 | Rest Parameters |
| EX 09 | For...of |
| EX 10 | Array `find()` |
| EX 11 | Array `map()` et `filter()` |
| EX 12 | Shorthand Properties and Methods |
| EX 13 | Classes |
| EX 14 | JavaScript Modules |

## Organisation des fichiers

- `EX-XX-Nom/` : dossier indépendant pour chaque exercice.
- `index.html` : page qui charge le script de l'exercice.
- `script.js` : code JavaScript utilisé dans l'exercice.
- `main.js` et `math.js` : fichiers utilisés pour illustrer les modules dans EX 14.
- `package.json` : configuration minimale associée à l'exercice des modules.

Les noms des dossiers indiquent le numéro et le thème de chaque exercice. Cette organisation permet de travailler sur une notion à la fois sans mélanger les fichiers.

## Prérequis

Pour suivre les exercices, il est recommandé de disposer de :

1. Un ordinateur avec un navigateur récent (Chrome, Firefox, Edge ou équivalent).
2. Visual Studio Code ou un autre éditeur de code.
3. Des notions de base en HTML et en JavaScript.
4. L'extension **Live Server** de VS Code, utile pour lancer les pages localement.

## Comment lancer un exercice ?

1. Télécharger puis extraire l'archive du projet.
2. Ouvrir le dossier `REDEM_MA_ES6_SPRINT01` dans Visual Studio Code.
3. Choisir le dossier de l'exercice à étudier, par exemple `EX-01-Variables`.
4. Ouvrir le fichier `index.html`.
5. Lancer la page avec **Open with Live Server**.
6. Dans le navigateur, appuyer sur `F12`, puis ouvrir l'onglet **Console**.
7. Lire les résultats affichés et comparer chaque résultat avec le code du fichier JavaScript.

Vous pouvez répéter ces étapes pour chacun des 14 exercices.

## Important — Exercice 14 : Modules

L'exercice EX 14 utilise `type="module"` ainsi que les instructions `import` et `export`. Les navigateurs appliquent des restrictions lorsque les modules sont ouverts directement depuis le système de fichiers.

Pour cette raison, il faut lancer `index.html` avec un serveur local, par exemple **Live Server** dans Visual Studio Code. Ne lancez pas cette page en ouvrant simplement le fichier depuis l'explorateur Windows.

## Conseils de travail

- Commencez par lire le code avant de lancer l'exercice.
- Exécutez la page et observez les messages dans la Console.
- Modifiez une petite partie du code pour tester votre compréhension.
- Essayez de prévoir le résultat avant de l'exécuter.
- Passez à l'exercice suivant lorsque vous comprenez l'idée principale.
- En cas d'erreur, vérifiez le nom du fichier, les parenthèses, les accolades et la Console du navigateur.

## À propos

**Nom du projet :** REDEM.MA — JavaScript ES6 — SPRINT 01  
**Nombre d'exercices :** 14  
**Technologies :** HTML5 et JavaScript (ES6+)  
**Utilisation :** apprentissage et pratique des fonctionnalités modernes de JavaScript.

Bon apprentissage et bon codage !
