This page will document the proper usage of the server-side mapeditor utility, which may be used to supply the data necessary to create Zombies maps. 

Note that this feature is temporary — eventually, there will be a custom client-side mod to make editing maps easier.

# Basics

The command `/mapeditor` is the base for everything mapeditor related. You can type "/mapeditor" to see a full list of related commands. This documentation will not cover each individual command, as many are self-explanatory once you understand how the tool works. 

### Creating a map

To create a map, first it is required to obtain an editor wand — similar to the one used for WorldEdit. Use `/mapeditor map wand` to get one.

Next, select the entire map by right-clicking on two corners, which define a 3-dimensional box. All playable areas, including any windows, must be within this bounds. It's okay to have unreachable areas in the map bounds, however, try not to make it *too* big as it may degrade AI performance in certain situations.

Then, run `/mapeditor map create [map-name]`, replacing `[map-name]` with the name of the map. The name can technically be whatever you want, but it *should* only contain characters in the ASCII character set, excluding any whitespace and quotation marks.

Once this is done, you should see a red particle outline surrounding the selected region.

### Editing an existing map

Editing an existing map is simple: load the SWM world in which the map was created using `/swm load [world-name]`, teleport to it using `/swm goto [world-name]` and finally run `/mapeditor map edit [map-name]`. Then, you may make additions as desired (although as of right now you cannot delete existing elements without manually editing the mapdata .json file). 

### Defining rooms

Rooms are defined by a multiple bounds, which are selected in the same way as map bounds: by choosing two corners which define the bounds. 

To add bounds to a room, run `/mapeditor room addbounds [room-name]`. If a room named `[room-name]` does not exist, it will be created and the selected bounds added. Run this command every time you want to add a selection to the room. Each bounds will be rendered in white particles, if done correctly.

Room bounds should cover the entire playable region of the room, in addition to all windows that are part of that room (*including* their entire interior, where mobs spawn). In general, it's recommended to try and limit the number of bounds as much as possible to improve performance. Room bounds can include areas which are not reachable by players or mobs. 

### Defining windows

Windows are defined in two parts: first, by their "face bounds", which only include the blocks that will be broken by mobs escaping it, and second by their "interior bounds" which includes only the inside of the window (typically, the small space where mobs spawn). It is important to note that interior bounds must *not* intersect the playable region, as they are used to teleport players out, thus preventing them from entering the window. 

Before you create windows, you should label each with a number, starting at 0, and continuing until all windows in the room are labelled. Start again at 0 for every room. 

To create "face bounds", and thus a window, run `/mapeditor window create` after selecting the face bounds. When doing so, **you must position yourself slightly away from the window on the ground**. Where you stand will be the point that mobs will try to navigate to when they break out of the window. When creating windows, start at the 0th window (that you labelled earlier), and go in numerical order from there. 

If you did this successfully, the face bounds should all be outlined in blue particles.

To create interior bounds, you will need to refer to windows by the numbers you assigned them earlier. To do this, select part of the interior, and run `/mapeditor window addbounds [window-index]`, where `[window-index]` is the number you marked. This command can be run multiple times for the same window; it will create multiple bounds. As in most cases, try to avoid creating too many interior bounds, as it can degrade performance. Also, window interior bounds must *not* overlap the playable region! If they do, players may be teleported, seemingly at random, if they wander into the invisible bounds.

### Defining doors

To create doors for a map, first mark all doors in the map with a number, starting at 0, as you would with windows. Then, starting at door 0, select all or part of it and run `/mapeditor door addbounds [door-index]`, where `[door-index]` is the number you marked. Doors must be contained in a room. Like rooms, doors can have any number of bounds, but it is a good idea to limit the number as much as possible. It is important to note that all blocks you select as part of the door bounds will be removed in-game when the door is opened. 

Once you have created the door bounds, you may add *sides* to the door. A door side defines a room which the door may open to, as well as the region in which the player must stand in order to open it from that side. To create a door side, first select a relatively large region in which the player will be *required* to stand in order to open the door successfully. As a rule of thumb, make sure the bounds is big enough so that the player cannot stand outside of it while still being able to reach one of the blocks that make up the door. Then, run `/mapeditor door side [door-index] [opens-to]`, where `[door-index]` is the number assigned to the door and `[opens-to]` is the name of the room that will be accessed when the player opens the door while standing in the side bounds you just selected.

There should be only 1 door side per room that may be opened when the player activates the door. Typically, this means that doors will have 2 sides (but doors with more than 2 sides are fully supported). 

### Defining spawnpoints

Spawnpoints are locations where mobs may spawn. There are two types of spawnpoints: window spawnpoints, and room spawnpoints. To create either, run `/mapeditor spawn create [spawnrule-name]` where `[spawnrule-name]` is the name of an already existing *spawnrule* (see the "Defining spawnrules" section for info). Spawnpoints will be created in the most recently selected block. Spawnpoints created in window bounds will be "window" spawnpoints, which apply a special AI that makes mobs attempt to escape the window. Spawnpoints created in a room will be room spawnpoints, which do not apply any "escape" AI. 

### Defining spawnrules 

Spawnrules determine what mobs can be spawned at spawnpoint. One spawnrule can be used by any number of spawnpoints. Spawnrules contain a set of mob types, and may act as either a "whitelist" or "blacklist".

To create a spawnrule, run `/mapeditor spawnrule create [spawnrule-name] [is-blacklist] [mob-names]`. `[spawnrule-name]` is the name of the spawnrule, which spawnpoints will reference. If `[is-blacklist]` is `true`, the spawnrule will use blacklist behavior; otherwise if `false` it will use whitelist behavior. `[mob-names]` should be a comma-separated list formatted like `mob_name,mob_name2,mob_name3` which defines the mobs in the spawnrule (filter).

### Defining shops

Shops can be created with the command `/mapeditor shop create [shop-type]`. If the shop is meant to be a perk shop, first select the block that you have to interact with in order to use the shop. For perks, this is typically a button, but it can technically be any block besides ones that don't have collision (like water, air, lava, ...)

For shops in which you don't interact with a block (armor, guns, ...), place a block where you want the armorstand/item to spawn, select it, and then run the command. The location where you are standing is used as the position for the shop's hologram. This will need manual adjustment either way, so don't bother getting it exact.

`[shop-type]` (currently) can be any of these values:

* ARMOR_SHOP,
* DOOR,
* GUN_SHOP,
* PERK_MACHINE,
* ULTIMATE_MACHINE,
* TEAM_MACHINE,
* POWER_SWITCH,
* LUCKY_CHEST,
* PIGLIN_SHOP

Disclaimer: I don't know if `PIGLIN_SHOP` actually works or not. Use at your own risk.

Additional data about the shop, such as the cost it takes to purchase items, the items themselves, and other things must be input manually and can't be done via the mapeditor. 

## **WIP: More documentation will be added eventually**