---
title: "React Basics 06 - Pokédex - Utiliser un state"
description: "Comprendre la notion de state dans React et apprendre à utiliser un state dans un composant."
show_toc: true
---

## Objectifs

- Comprendre la notion de state dans React
- Apprendre à utiliser un state dans un composant.

## Pré-requis


[React Basics 05 - Pokédex - Typer les props avec TypeScript](https://simplonco.github.io/dev-web-react-basics-05-pokedex-typer-les-props-avec-typescript/)


## Introduction

Dans les ressources précédentes, nous avons vu comment créer des composants, utiliser les props et les typer avec Typescript.

Nous allons maintenant découvrir ce qu'est le state dans React.

## Le state

Nous avons vu au travers des ressources précédentes comment récupérer des valeurs venant de l'extérieur d'un composant grâce aux `props`. Nous allons maintenant voir comment gérer des valeurs dynamiques à l'intérieur d'un composant grâce au state.

Dans React, un "state" est géré avec des fonctions de type "hook" : ce sont des fonctions dont le nom commence par `use`. Dans le cas d'un state, tu vas "prévenir" React que tu veux utiliser un état à l'intérieur de ton composant avec le hook `useState` (littéralement, "utiliser un état"). Comment ça se présente ?

Regardons déjà ce que nous retourne ce fameux hook `useState` :

```jsx
import { useState } from "react";

function App() {
  const state = useState("hello");

  console.log(state)

  return <p>Hello world !</p>;
}

export default App;
```

Tu peux voir que `useState` te renvoie un tableau avec deux éléments : le premier est une valeur, et le second est une fonction `dispatchSetState`.

Le premier élément de ce tableau est en fait la valeur dynamique que nous voulons manipuler dans notre composant : cela pourrait être un état coché/décoché par exemple. La chaine de caractères `"hello"` en paramètre du `useState` est la valeur initiale : vois ça comme la valeur par défaut d'une case à cocher.

Le second élément est une fonction qui va te permettre de mettre à jour la première valeur qui représente ton état. Il est d'usage de nommer cette fonction par le préfixe `set` suivi du nom de l'état.

```jsx
import { useState } from "react";

function App() {
  const [greeting, setGreeting] = useState("hello");

  console.log(greeting); // "hello"
  console.log(setGreeting); // function dispatchSetState

  return <p>{greeting}</p>;
}

export default App;
```

Pour mettre à jour l'état, il te suffit d'appeler la fonction `setGreeting` en lui passant la nouvelle valeur :

```jsx
import { useState } from "react";

function App() {
  const [greeting, setGreeting] = useState("hello");

  return (
    <div>
      <p>{greeting}</p>
      <button type="button" onClick={() => setGreeting("bonjour")}>
        Dire bonjour
      </button>
    </div>
  );
}

export default App;
```

En cliquant sur le bouton, la valeur de `greeting` passe de `"hello"` à `"bonjour"` et le composant est rerendu avec la nouvelle valeur.

### Utiliser le state dans un composant

Reprenons notre composant `PokemonCard` de la ressource précédente. Nous allons ajouter un state pour gérer le nom du pokemon à afficher.

```jsx
import { useState } from "react";
import "./App.css";

import PokemonCard from "./components/PokemonCard";

const pokemonList = [
  {
    name: "bulbasaur",
    imgSrc:
      "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/1.png",
  },
  {
    name: "mew",
  },
];

function App() {
  const [pokemonName, setPokemonName] = useState("bulbasaur");

  const pokemon = pokemonList.find((pokemon) => pokemon.name === pokemonName);

  if (pokemon == null) {
    throw new Error("Invalid pokemon name");
  }

  return (
    <div>
      <nav>
        <button type="button" onClick={() => setPokemonName("bulbasaur")}>
          bulbasaur
        </button>
        <button type="button" onClick={() => setPokemonName("mew")}>
          mew
        </button>
      </nav>
      <PokemonCard pokemon={pokemon} />
    </div>
  );
}

export default App;
```

Nous avons créé un state `pokemonName` avec `useState("bulbasaur")` qui initialise le nom du pokemon à afficher avec `"bulbasaur"`.

Les deux boutons permettent de changer le nom du pokemon en appelant `setPokemonName` avec le nom du pokemon correspondant.

### Résumé

- Le hook `useState` permet de créer un state dans un composant
- Il retourne un tableau avec la valeur et une fonction pour la mettre à jour
- La fonction de mise à jour déclenche un rerendu du composant
- La valeur initiale est passée en paramètre de `useState`

---

[Voir la solution](solution){:.alert-info}
