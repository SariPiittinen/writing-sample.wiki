
Represents a Pokémon's entry in a Pokédex for Pokémon Red, Green, Blue & Yellow.

|Element|  |Description|Type|Notes|
|-------|--|-----------|----|-----|
|pokemon|  |Top level|pokemon data object||
| |id   |The Pokémon's ID|integer||
| |num  |The Pokémon's number|integer|Range: 001-151|
| |name |The Pokémon's name||
| |img  |URL for the Pokémon's image|string|Format is http://www.serebii.net/pokemongo/pokemon/{num}.png|
| |type |The Pokémon's type|array|Valid values: Bug, Dragon, Electric, Fighting, Fire, Flying, Ghost, Grass, Ground, Ice, Normal, Poison, Psychic, Rock, Water|
| |height|The Pokémon's height|float|In meters|