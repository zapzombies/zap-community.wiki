This page will document the proper usage of the server-side mapeditor utility, which may be used to supply the data necessary to create Zombies maps. 

Note that this feature is temporary — eventually, there will be a custom client-side mod to make editing maps easier.

# Basics

The command `/mapeditor` is the base for everything mapeditor related. You can type "/mapeditor" to see a full list of related commands. This documentation will not cover each individual command, as many are self-explanatory once you understand how the tool works. 

### Creating a map

To create a map, first it is required to obtain an editor wand — similar to the one used for WorldEdit. Use `/mapeditor map wand` to get one.

Next, select the entire map by right-clicking on two corners, which define a 3-dimensional box. All playable areas, including any windows, must be within this bounds. It's okay to have unreachable areas in the map bounds, however, try not to make it *too* big as it may degrade AI performance in certain situations.

Then, run `/mapeditor map create [map-name]`, replacing `[map-name]` with the name of the map. The name can technically be whatever you want, but it *should* only contain characters in the ASCII character set, excluding any whitespace and quotation marks.

Once this is done, you should see a red particle outline surrounding the selected region.

### Defining rooms

Rooms are defined by a multiple bounds, which are selected in the same way as map bounds: by choosing two corners which define the bounds. 

To add bounds to a room, run `/mapeditor room addbounds [room-name]`. If a room named `[room-name]` does not exist, it will be created and the selected bounds added. Run this command every time you want to add a selection to the room. Each bounds will be rendered in white particles, if done correctly.

Room bounds should cover the entire playable region of the room, in addition to all windows that are part of that room (*including* their entire interior, where mobs spawn). In general, it's recommended to try and limit the number of bounds as much as possible to improve performance. Room bounds can include areas which are not reachable by players or mobs. 

### Defining windows

Windows are defined in two parts: first, by their "face bounds", which only include the blocks that will be broken by mobs escaping it, and second by their "interior bounds" which includes only the inside of the window (typically, the small space where mobs spawn). It is important to note that interior bounds must *not* intersect the playable region, as they are used to teleport players out, thus preventing them from entering the window. 

Before you create windows, you should label each with a number, starting at 0, and continuing until all windows in the room are labelled. Start again at 0 for every room. 

To create "face bounds", and thus a window, run `/mapeditor window create` after selecting the face bounds. When doing so, **you must position yourself slightly away from the window on the ground**. Where you stand will be the point that mobs will try to navigate to when they break out of the window. When creating windows, start at the 0th window (that you labelled earlier), and go in numerical order from there. 

If you did this successfully, the face bounds should all be outlined in blue particles.

To create interior bounds, you will need to refer to windows by the numbers you assigned them earlier. To do this, select part of the interior, and run `/mapeditor window addbounds [window-index]`, where `[window-index]` is the number you marked. This command can be run multiple times for the same window; it will create multiple bounds. As in most cases, try to avoid creating too many interior bounds, as that may degrade performance. 

