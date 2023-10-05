Welcome to my API documentation samples! 

# Table of Contents
1. [Introduction](#Introduction)
   - [What are the goals of the document?](#What-are-the-goals-of-the-document)
   - [Why this document?](#Why-this-document)
   - [What challenges did I face?](#What-challenges-did-I-face)
2. [JSON Documentation for a Pokemon Go Pokedex](#JSON-Documentation-for-a-Pokemon-Go-Pokedex)
3. [Deliverable](#Deliverable)
4. [Summary](#Summary)

# What are the goals of the document?
# What challenges did I face?


# JSON Documentation for a Pokemon Go Pokedex

Represents a Pokémon's entry in a Pokédex for Pokémon GO.

|Element|  |Description|Type|Notes|
|-------|--|-----------|----|-----|
|pokemon|  |Top level|pokemon data object||
| |id   |The Pokémon's ID|integer||
| |num  |The Pokémon's number|integer|Range: 001-151|
| |name |The Pokémon's name|string||
| |img  |URL source for the Pokémon's image|string|Format is http://www.serebii.net/pokemongo/pokemon/{num}.png where {num} is the Pokémon's number|
| |type |The Pokémon's elemental type|array of type values|Can have these values: "Bug", "Dragon", "Electric", "Fighting", "Fire", "Flying", "Ghost", "Grass", "Ground", "Ice", "Normal", "Poison", "Psychic", "Rock", "Water"|
| |height|The Pokémon's height|string|In meters|
| |weight|The Pokémon's weight|string|In kilograms|
| |candy|Dedicated candy that increases all the Pokémon's stats at once|string||
| |candy_count|How many candies it takes to evolve the Pokémon to the next evolution|integer||
| |egg|The distance the player needs to walk for the Pokémon's egg to hatch|string|In kilometers|
| |spawn_chance|The chance rate for the Pokémon to spawn|float||
| |avg_spawns|Average spawn rate for the Pokémon|integer|Verify|
| |spawn_time|For how long the Pokémon spawns at a spawn point|string|Format is MM:SS|
| |multipliers|Multiplier for scaling the attributes of a Pokémon during an evolution|array of float values|Verify|
| |weaknesses|The Pokémon's elemental weaknesses|array of type values|Can have these values: "Bug", "Dragon", "Electric", "Fighting", "Fire", "Flying", "Ghost", "Grass", "Ground", "Ice", "Normal", "Poison", "Psychic", "Rock", "Water"|
| |next_evolution|The Pokémon's next evolutions|array of pokemon objects||

**Note:**

"Verify" means that the specific meaning of an element is unclear and I would ask the dev team to clarify it. 