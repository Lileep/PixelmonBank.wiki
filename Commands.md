Pixelmon Bank commands begin with `pixelmonbank`, they also have several aliases: 
`pixelbank`, `pokemonbank`, `pokebank`, `pbank`, `pbk`

## Send

> /pixelmonbank send <slot>

Send out your pokemon in `<slot>` to Pixelmon Bank.

Add `-f` parameter to force send if you're an admin.


## See

> /pixelmonbank see [<page_number>]

See all your pokemons in Pixelmon Bank.

Specify a page number to directly see that page. Leave it blank to see the 1st page.


## Get

> /pixelmonbank get <id>

Get pokemons which has an integer id `<id>` in database from Pixelmon Bank.

This command is often executed in `pixelmonbank see` GUI.


## Get all

> /pixelmonbank getall

Get all your pokemons from Pixelmon Bank.


## Delete all

> /pixelmonbank deleteall <player_name>

Delete all pokemons of `<player_name>` from Pixelmon Bank.

It has an alias: `pbk delall <player_name>`


## Reload

> /pixelmonbank reload

Reload this mod to apply changes.

Note that if you changed SQL details, it's recommend to restart your server instead of reloading the config.