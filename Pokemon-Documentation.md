# Properties

`name: string` - Name of the Pokémon, used internally.

`displayName: string` - Display name of the Pokémon (e.g. "Mr. Mime").

`species: string` - The Pokémon's species.

`generation: number` - The Pokémon's originating Generation.

`index: number` - The species Pokedex ID.

`apiIndex: number` - The internal ID of the Pokémon in PokeAPI's database. 

`baby: boolean` - Whether the Pokémon is a baby or not.

`arctype: Arctype` - The [Arctype](https://github.com/ratquaza/pokedex2.js/wiki/Arctype-Enum) of the Pokémon.

`formtype: FormType` - The [FormType](https://github.com/ratquaza/pokedex2.js/wiki/FormType-Enum) of the Pokémon.

`regional: Regional` - The [Regional](https://github.com/ratquaza/pokedex2.js/wiki/Regional-Enum) form of the Pokémon.

`types: string[]` - The Pokémon's [Typings](https://pokemondb.net/type).

`forms: string[]` - All the Pokémon's different forms.

`eovlutions: string[]` All of the evolutions available to the species.

# Methods

`getSprite(bool front = true, bool female = false, bool shiny = false)` - Returns the sprite that matches the criteria. If the Pokemon has no gender differences, the Male sprites will be returned.