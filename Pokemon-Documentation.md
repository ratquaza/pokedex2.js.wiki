# Pokemon Dcumentation

## Properties

`name` - Display name of the Pokemon (e.g. "Mr. Mime").

`id` - The Pokemon's Pokedex ID.

`generation` - The Pokemon's originating Generation.

`_internalPokemonName` - The internal name of the Pokemon (e.g. "mr-mime-galar").

`_internalSpeciesName` - The internal name of the Pokemon as a species (e.g. "mr-mime").

`_apiID` - The internal ID of the Pokemon in PokeAPI's database. For base forms/default forms, this ID corresponds to the Pokedex ID.

`isDefault` - Whether the Pokemon is the default form for the species.

`isBaby` - Whether the Pokemon is a baby or not.

`arctype` - The [Arctype](https://github.com/ratquaza/pokedex2.js/wiki/Arctype-Enum) of the Pokemon.

`formtype` - The [FormType](https://github.com/ratquaza/pokedex2.js/wiki/FormType-Enum) of the Pokemon.

`regional` - The [Regional](https://github.com/ratquaza/pokedex2.js/wiki/Regional-Enum) form of the Pokemon.


## Methods

`getSprite(bool front = true, bool female = false, bool shiny = false)` - Returns the sprite that matches the criteria. If the Pokemon has no gender differences, the Male sprites will be returned.

`getBoxSprite(bool shiny = true)` - Returns the box sprite that matches the criteria.

`getForms()` - Returns a `string[]` of all forms by names except for the current Pokemon form that can be retrieved with the Pokedex. Returns an empty array for Pokemon with no forms.

`getEvolutions()` - Returns a `string[]`. Returns an empty array on Pokemon with no evolutions, or Pokemon that are not the default form.

`getTyping()` - Returns a `Type[]` of all the Type's the current Pokemon is.