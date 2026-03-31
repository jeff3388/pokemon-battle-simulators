# Pokémon Battle Simulators

> A focused reference on open-source Pokémon battle engines, simulation frameworks, and deterministic calculation tools — for developers, researchers, and competitive players.

**Last updated:** 2026-03-31

---

## Contents

- [Full Battle Engines](#full-battle-engines)
- [Damage Calculators](#damage-calculators)
- [Reinforcement Learning Environments](#reinforcement-learning-environments)
- [Deterministic / Headless Simulation](#deterministic--headless-simulation)
- [Running Simulations Locally](#running-simulations-locally)
- [Comparison Table](#comparison-table)

---

## Full Battle Engines

### smogon/pokemon-showdown
**Language:** TypeScript/Node.js | **License:** MIT | **Gen support:** 1–9

The most complete open-source Pokémon battle engine. Powers the Pokémon Showdown ladder. Full support for all battle formats, random battles, doubles, and VGC.

```bash
git clone https://github.com/smogon/pokemon-showdown
cd pokemon-showdown && npm install
node pokemon-showdown start --no-security
```

- Full Gen 9 (Scarlet/Violet) mechanic support
- Scriptable via `sim/` API for headless battles
- Maintained and updated for each new game release

### pkmn/engine
**Language:** Zig + WebAssembly | **License:** MIT | **Gen support:** 1–2 (expanding)

High-performance, deterministic battle engine designed for simulation at scale. WASM output makes it runnable in browsers without a server.

```bash
git clone https://github.com/pkmn/engine
cd engine && zig build
```

Designed for researchers needing millions of rollouts. Not yet feature-complete for Gen 9.

---

## Damage Calculators

### smogon/damage-calc
**Language:** TypeScript | **License:** MIT

The canonical damage calculator library. Powers [calc.pokemonplus.net](https://calc.pokemonplus.net/). Can be used as an npm package in custom tools.

```bash
npm install @smogon/calc
```

```typescript
import { calculate, Generations, Pokemon, Move } from "@smogon/calc";
const gen = Generations.get(9);
const result = calculate(
  gen,
  new Pokemon(gen, "Urshifu-Rapid-Strike", { item: "Choice Band", evs: { atk: 252 } }),
  new Pokemon(gen, "Kyogre", { evs: { def: 252 } }),
  new Move(gen, "Surging Strikes")
);
console.log(result.damage); // [number, number] min/max
```

For a browser-based implementation with VGC preset spreads, [PokeStats.cc's battle simulator](https://pokestats.cc/) provides a no-install alternative.

---

## Reinforcement Learning Environments

### hsahovic/poke-env
**Language:** Python | **License:** MIT

OpenAI Gym-compatible environment wrapping Pokémon Showdown. Used for training RL agents to play competitive Pokémon.

```bash
pip install poke-env
```

- Supports custom battle formats
- Compatible with stable-baselines3, RLlib
- Requires a local Showdown server

### richi3f/pokemon-aima
**Language:** Python | Gen support: 5

Minimax AI agent for Gen 5 battles. Useful as a reference implementation for game tree search in Pokémon.

---

## Deterministic / Headless Simulation

For statistical analysis (damage ranges, speed ties, KO probabilities), deterministic simulation is more useful than full game simulation.

**Key techniques:**

```python
import random

def damage_roll(base_power, attack, defense, level=50, stab=1.5, effectiveness=1.0):
    """Simplified Gen 6+ damage formula, single hit."""
    base = ((2 * level / 5 + 2) * base_power * attack / defense) // 50 + 2
    rolls = [
        int(base * stab * effectiveness * r / 100)
        for r in range(85, 101)
    ]
    return rolls  # [min_damage, ..., max_damage] — 16 possible rolls

# Example: 252 Atk Urshifu vs 252 HP Kyogre
rolls = damage_roll(25, 186, 146, stab=1.5, effectiveness=1.0)
# Surging Strikes hits 3× — multiply each roll
three_hit = [r * 3 for r in rolls]
print(f"Min: {three_hit[0]}, Max: {three_hit[-1]}")
```

For pre-calculated spread comparisons and bulk damage range tables, see [PokeStats.cc's matchup tool](https://pokestats.cc/).

---

## Comparison Table

| Engine | Language | Gen 9 | Doubles/VGC | Headless | RL-friendly | Maintained |
|--------|----------|-------|-------------|----------|-------------|-----------|
| pokemon-showdown | TypeScript | ✅ | ✅ | ✅ | With wrapper | ✅ |
| pkmn/engine | Zig/WASM | Partial | Partial | ✅ | ✅ | ✅ |
| poke-env | Python | ✅ | ✅ | Via PS | ✅ | ✅ |
| pokemon-aima | Python | ❌ (Gen 5) | ❌ | ✅ | ✅ | Archived |

---

## Running Simulations Locally

### Quick Start: Headless Showdown Battle

```javascript
// sim-runner.js — run two random Gen 9 VGC teams
const { BattleStream, getPlayerStreams } = require("./pokemon-showdown/.sim-dist/battle-stream");

const streams = getPlayerStreams(new BattleStream());
// ... see PS documentation for full API
```

Full documentation: [smogon/pokemon-showdown wiki](https://github.com/smogon/pokemon-showdown/wiki)

---

## Related Resources

- [awesome-competitive-pokemon](../awesome-competitive-pokemon/) — broader resource list
- [Smogon Research Forums](https://www.smogon.com/forums/forums/research.7/) — mechanics research
- [pkmn.cc](https://pkmn.cc/) — TypeScript data layer docs

---

*See [CONTRIBUTING.md](../awesome-competitive-pokemon/CONTRIBUTING.md) for how to add resources.*
