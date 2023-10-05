
Represents a Pokémon's entry in a Pokédex for Pokémon Red, Green, Blue & Yellow.

|Element|  |Description|Type|Notes|
|-------|--|-----------|----|-----|
|pokemon|  |Top level|pokemon data object||
| |id   |The Pokémon's ID|integer||
| |num  |The Pokémon's number|integer|Range: 001-151|
| |name |The Pokémon's name|string||
| |img  |URL for the Pokémon's image|string|Format is http://www.serebii.net/pokemongo/pokemon/{num}.png|
| |type |The Pokémon's elemental type|array|Can have these values: "Bug", "Dragon", "Electric", "Fighting", "Fire", "Flying", "Ghost", "Grass", "Ground", "Ice", "Normal", "Poison", "Psychic", "Rock", "Water"|
| |height|The Pokémon's height|string|In meters|
| |weight|The Pokémon's weight|string|In kilograms|
| |candy|Dedicated candy that increases all the Pokémon's stats at once|string||
| |candy_count|check|integer||
| |egg|The walking length in game it takes for the Pokémon's egg to hatch|string|In kilometers|
| |spawn_chance|The chance for the Pokémon to spawn|float||
| |avg_spawns||integer||
| |spawn_time|How many steps it takes to decrease the remaining number of Egg cycles by 1|string||
| |multipliers||array of float values||
| |weaknesses|The Pokémon's elemental weaknesses|string|Can have these values: "Bug", "Dragon", "Electric", "Fighting", "Fire", "Flying", "Ghost", "Grass", "Ground", "Ice", "Normal", "Poison", "Psychic", "Rock", "Water"|
| |next_evolution|The Pokémon's next evolutions|array of pokemon objects||