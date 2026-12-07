## Placing a platform

1. In the editor (see [[Map Editor]]), choose **platform** with the mouse wheel, or from the Platforms tab of the entity browser (`E`).
2. Hold the left button and drag out the platform's size.
3. Move it by dragging, or nudge it with the numpad (`8` `4` `2` `6`) while the pointer is over it.
4. `C` and `V` copy and paste it, to place the same platform again.

## Kinds of platform

| Kind | What it does |
|---|---|
| `platform` | stays put; solid or one-way (see below) |
| `platform_x` / `platform_y` | moves left and right, or up and down; `[` / `]` set how far. Always one-way |
| `platform_s` | swings from a chain; `[` / `]` set the swing. Always one-way |
| `platform_f` | falls: sinks while stood on and floats back; solid or one-way |

## Solid or one-way

A **solid** platform blocks from every side. A **one-way** platform is drawn behind, in a darker colour: the player stands on it from above, jumps through it from below, and drops through it with down + jump.

- Hover over a platform and press `B` to switch it between solid and one-way. New platforms are then placed the same way, and the panel at the bottom left says which ("solid" or "one-way").
- Press `B` with nothing under the pointer to change only how new platforms are placed.
- Moving and swinging platforms are always one-way.

## Its look

Hover over a platform and:

- `Y` + wheel picks its texture;
- `U` + wheel picks its surface, the grass, rock or other crust along its top (0 for none).

## Slopes and other shapes

Any platform can be reshaped into hills, ramps, arches and other outlines:

1. Hover over the platform and press `Q`. Its outline appears as points.
2. Drag a point to move it. Click on the outline to add a point, right click a point to remove it. `[` and `]` respace the points (40px apart by default).
3. Press `Q` again when done.

The top edges of the shape are what the player walks on. Keep slopes under about 50 degrees, or they act as walls.

## Holes

A **hole** cuts through solid platforms, for windows, tunnels and archways. Drag it out like a platform; `Q` shapes it the same way. Holes cut only solid platforms, not one-way ones behind them: switching a platform to one-way with `B` fills its holes in.

![Shaping a slope](https://raw.githubusercontent.com/Jigoku/boxclip/master/screenshots/2.jpg)
