---
title: "React Basics 06 - Pokédex - Utiliser un state - Solution"
description: "Solution de l'exercice : utiliser un state dans un composant React."
show_toc: true
parent: React Basics 06 - Pokédex - Utiliser un state
---

Ce que tu devrais avoir dans :

<details markdown="1">
<summary>App.tsx</summary>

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

</details>
