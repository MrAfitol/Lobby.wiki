# Commands

## Lobby
`lobby` - Lobby parent command.

## Addloc

`lobby addloc room/static` - Add a new custom location.

`lobby addloc room` - Add a new custom location in the place and room where the player is located.

`lobby addloc static` - Add a new lobby location on the place where the player is located. (Use for places that will not change their position, for example, outside)

## Removeloc

`lobby removeloc room/static (index)` - Remove a new custom location.

`lobby removeloc room (index)` - Remove a new custom room location by index. (The index can be found using the command `loclist room`)

`lobby removeloc static (index)` - Remove a new custom location by index. (The index can be found using the command `loclist static`)

## Loclist

`lobby loclist all/room/static` - Display a list of custom locations in the console.

`lobby loclist all` - Displays the full list of custom locations. (Does not display their index.)

`lobby loclist room` - Displays a list of custom room locations.

`lobby loclist static` - Displays a list of custom locations.

## Tploc

`lobby tploc room/static (index)` - Teleport to a custom location.

`lobby tploc room (index)` - Teleport to a custom room location. (The index can be found using the command `loclist room`)

`lobby tploc static (index)` - Teleport to a custom location. (The index can be found using the command `loclist static`)

## Getlocaldata

`lobby getlocaldata` - Shows the exact position and rotation in the room where the player is located.