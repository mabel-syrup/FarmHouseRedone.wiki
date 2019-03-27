Defining walls and floors allows custom maps to change the shape of the farmhouse drastically while allowing new walls and floors to be changed with wallpaper and flooring items.

By making use of the **labels**, mappers can make complex room shapes, such as L-shaped hallways, which can be walled or floored as a single room.

While overlapping wall or floor definitions will not cause errors, it will result in odd behavior, and should be avoided.

## Map Property Format
### `Walls` `x y label width height` [repeatable]
### `Floors` `x y label width height` [repeatable]

## Overview


## Example
![](https://i.gyazo.com/5c64d28bfa93324c681725fa8a74a437.png)

In this example, we have a wall we wish to define.  This wall is part of our hallway, so we will give it a label like `Hall`.  The green square marks the X and Y coordinate, (13, 5), for this wall.  The coordinate is always the top left corner.  To find the width, we simply count how many tiles wide the wall is.  Counting always starts with the coordinate tile, so a wall that is only one tile wide is given a width of 1, not 0.  We do the same for our height, and now we have our wall definition.

`Walls` `13 5 Hall 4 3`

Our hallway has a complex structure, and so we need to use multiple wall definitions.  The doorways on either side are supposed to match the wallpaper in our hallway.  To do that, we first need to get their coordinates, widths, and heights again.

![](https://i.gyazo.com/b0d1901ecbd97c897a659e33292e09b7.png)

Having done that, just by giving them the same label, these walls are now part of the same "room".  Any wallapaper applied to one of them will be applied to all of them.  Using these numbers, our property should now look like this:

`Walls` `13 5 Hall 4 3 11 6 Hall 2 3 17 6 Hall 2 3`

If this is too difficult to read, or you're having issues with things being out of order, you can use a "space equivalent" to help separate them.  To find a list of space equivalents, please visit the [Map Properties](https://github.com/mjSurber/FarmHouseRedone/wiki/Map-Properties) page.

`Walls` `(13 5 Hall 4 3, 11 6 Hall 2 3, 17 6 Hall 2 3)`

![](https://i.gyazo.com/b0d0760360b6b2b2fd477d4b74017c03.png)

This is the result.  Three separate walls, all acting as a single wall when using wallpaper.