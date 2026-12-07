Boxclip's editor builds maps inside the game: what you place is what you play.

[![The entity browser](https://raw.githubusercontent.com/Jigoku/boxclip/master/screenshots/3.jpg)](https://raw.githubusercontent.com/Jigoku/boxclip/master/screenshots/3.jpg)

## Starting

On the title screen choose **Edit Map** to open a map, or **New Map** to start from an empty one. Press `H` at any time for the editor's keys (also listed on [[Controls]]).

## Placing things

- The panel at the bottom left shows what a click places. Change it with the mouse wheel, or press `E` for the **entity browser**: everything placeable, by kind (platforms, pickups, enemies, props, bouncy things, hazards and markers), as thumbnails.
- **Left click** places; for platforms, holes, decals and kill areas, **drag** out the size. An outline shows what a click would place.
- **Right click** (or `Del`) removes what's under the pointer. **Left drag** moves it, and the numpad nudges it to the next grid line.
- **The grid:** `G` steps through grid sizes. Things snap by their top left corner to the grid as you place, drag or nudge them; `N` turns snapping off (the grid still shows) for free placement. While you edit, a checkerboard stands in for the map's background, its squares lined up with the grid.
- `C` / `V` copy and paste. `Ctrl`+`Z` undoes, `Ctrl`+`Shift`+`Z` redoes.

Hover over something to change it: `R` + wheel rotates, `F` flips, `B` makes a platform solid or one-way, `[` / `]` change how far it travels (a grid step at a time), swings or how fast it goes, and `Y` + wheel picks its texture. See [[Editing - Platforms]] for platforms, slopes and holes.

## Every map needs

- a **spawn** (from the Markers tab): where the player starts;
- a **goal**: where the level ends;
- ideally **checkpoints** along the way.

A **doorway** leads to another map: hover over it and use `Y` + wheel to choose which. A doorway set to *back* returns to the map the player came from, which suits bonus rooms.

## The map's settings

`F2` opens the map settings: title and description (shown on the level's splash screen), theme (the colours of platforms and sky), background, weather (snow, rain or wisps), music, and colours of your own. `T` and `-` / `=` also step through themes and music directly, and `L` shows the map's background while you edit, in place of the checkerboard.

## Play testing

`F1` switches between editing and playing the map where you are. `X` takes the camera back to the spawn. While editing, `P` pauses moving platforms and enemies, so they hold still while you work on them.

## Saving

`F3` saves, asking for a name. Maps are saved in the `maps` folder of the game's save folder, which `F11` opens (on Linux, `~/.local/share/love/boxclip/maps/`). A saved map with the same name as a built-in one is used in its place; saved maps are tagged in the **Play Map** and **Edit Map** lists.

To share a map, send its file from the `maps` folder. Only open maps from people you trust.
