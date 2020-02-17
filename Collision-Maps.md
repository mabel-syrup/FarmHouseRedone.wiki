FarmHouseRedone can replace the Farmhouse and Greenhouse exteriors on the Farm map.  

## Farmhouse
The farmhouse exterior can be replaced by providing a map under asset key `Maps/Collision_FarmHouse` or as a file `Collision_FarmHouse.tbin` in FarmHouseRedone's `/assets/maps/` folder.  For the upgraded versions of the house, add a the upgrade level to the name (e.g. `Maps/Collision_FarmHouse1` or `/assets/maps/Collision_FarmHouse1.tbin` for the first farmhouse upgrade).  

FarmHouseRedone checks these maps for a couple of special properties:

### `Porch` `x y`
This map property sets the location where the player's spouse will stand when spending time on the porch.

### `Chimney` `[x y]`
This is a **tile** property, set on one or more tiles in the `Buildings` layer.  The coordinates are **pixel** coordinates relative to the tile.  If no coordinates are given, the center of the tile will be used.  This is where smoke comes out.


## Greenhouse

The greenhouse exterior can be replaced by providing a map file, `Collision_GreenHouse.tbin`, in FarmHouseRedone's `/assets/maps/` folder.