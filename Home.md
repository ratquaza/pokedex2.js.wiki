Welcome to the pokedex2.js wiki!

Basic usage

```
const dex = require("pokedex2.js");

dex("rayquaza").then((p) => /.../);
dex(151).then((p) => /.../);
// Basic obtaining of data

dex.massLoad().then(() => /.../);
// Load all possible data from PokeAPI

dex.getLoaded()
// Retrieve all currently loaded Pokemon

dex.exists(151)
// Checks if the Pokemon has been loaded
```