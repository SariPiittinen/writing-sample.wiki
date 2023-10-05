Welcome to my API documentation samples! 

# Table of Contents
1. [Introduction](#Introduction)
   - [What are the goals of the document?](#What-are-the-goals-of-the-document)
   - [What challenges did I face?](#What-challenges-did-I-face)
2. [JSON Documentation for a Pokemon Go Pokedex](#JSON-Documentation-for-a-Pokemon-Go-Pokedex)
3. [API REST Documentation](#API-REST-Documentation)
4. [Summary](#Summary)

# What are the goals of the document?

Pokedex: This documentation aims to show my ability to document raw json data into a table. The data was discovered [here](https://github.com/jdorfman/awesome-json-datasets#gaming).

# What challenges did I face?

Pokedex: I initially thought I was working on a Pokedex for a traditional Pokemon game, and then discovered it was for Pokemon GO instead. This means that the JSON content included some features I was unfamiliar with, and the documentation required much more googling and searching than I had anticipated. There are still some elements I would have to verify from the dev team, and these are marked in the Notes section.


# JSON Documentation for a Pokemon Go Pokedex

Represents a Pokemon's entry in a Pokedex for Pokemon GO.

|Element|  |Description|Type|Notes|
|-------|--|-----------|----|-----|
|pokemon|  |Top level|pokemon data object||
| |id   |The Pokemon's ID|integer||
| |num  |The Pokemon's number|integer||
| |name |The Pokemon's name|string||
| |img  |URL source for the Pokemon's image|string|Format is http://www.serebii.net/pokemongo/pokemon/{num}.png where {num} is the Pokemon's number|
| |type |The Pokemon's elemental type|array of type values|Can have these values: "Bug", "Dragon", "Electric", "Fighting", "Fire", "Flying", "Ghost", "Grass", "Ground", "Ice", "Normal", "Poison", "Psychic", "Rock", "Water"|
| |height|The Pokemon's height|string|In meters|
| |weight|The Pokemon's weight|string|In kilograms|
| |candy|Dedicated candy that increases all the Pokemon's stats at once|string||
| |candy_count|How many candies it takes to evolve the Pokemon|integer||
| |egg|The distance the player needs to walk for the Pokemon's egg to hatch|string|In kilometers|
| |spawn_chance|The chance rate for the Pokemon to spawn|float||
| |avg_spawns|Average spawn rate for the Pokemon|integer|Verify|
| |spawn_time|For how long the Pokemon spawns at a spawn point, in minutes|string|Format is MM:SS|
| |multipliers|Multiplier for scaling the attributes of a Pokemon during an evolution|array of float values|Verify|
| |weaknesses|The Pokemon's elemental weaknesses|array of type values|Can have these values: "Bug", "Dragon", "Electric", "Fighting", "Fire", "Flying", "Ghost", "Grass", "Ground", "Ice", "Normal", "Poison", "Psychic", "Rock", "Water"|
| |next_evolution|The Pokemon's next evolutions|array of pokemon objects||

**Note:**

"Verify" means that the specific meaning of an element is unclear and I would ask the dev team to verify it. Particularly, the difference between elements "spawn_chance" and "avg_spawns" is unclear.

# API REST Documentation

# Summary