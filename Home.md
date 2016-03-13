# API

Exposed variables are nested in `window.agar` object.
Eg, `window.agar.myCells` is an array described below.

## Read-only variables

* `allCells` is 
  an object that contains all visible cells.
  Keys are cell IDs, and values are cell objects (see «Cell object members» below).
* `myCells` is
  an array that contains IDs of player's cells.
  Note that it can contain IDs of dead cells, so you need to check ID's presence inside of `allCells`.
* `top` is
  an array that contains current leaderboard. Each array item is an object with `id` and `name` keys.
* `topTeams` is
  an array that represents the pie chart of team mode leaderboard.
* `ws` is
  a URI of the current agar server.
  Example value is `"ws://37.187.163.130:1506"`.
* `dimensions` is
  an array of four elements that represents a rectangle centered around the player's position. The coordinates do not extend past the edge of the playing field.
  Layout: `[minX, minY, maxX, maxY]`.
* `region` is
  a string that represents the current region and game mode.
  It might lie to you if a player didn't connect using original game UI.
  Example value is `"EU-London:experimental"`.
* `dommousescroll` is
  a Firefox-specific event listener that is bound by original client on `"DOMMouseScroll"`.
  Use case: call `document.removeEventListener()` on it.
* `rawViewport` is an object with keys `x`, `y` and `scale`. `allCells` contains all cells within the rectangle `x ± 1024/scale` by X and `y ± 600/scale` by Y.
* `aliveCellsList` is
  an array of Cell objects.
* `eatenCellsList` is
  an array of Cell objects.
* `drawScale` is
  a numeric value that represents the real pixel/game unit ratio.

## Read-write variables

| Name | Type | Default value | Description |
|---|---|---|---|
| `scale` | `Number` | `1` | Zoom factor, controlled with the mouse wheel by the user. |
| `minScale` | `Number` | `1` | Set less than `1` to allow the user to zoom out further. |
| `showStartupBg` | `Boolean` | `true` | Set to `false` to disable the drawing of startup background. |
| `disableRendering` | `Boolean` | `false` | Set to `true` to disable game rendering to save a lot of CPU cycles. |
| `drawGrid` | `Boolean` | `true` | Set to `false` to disable grid drawing to save CPU cycles. |

## Cell object members

Field members added by Expose:
* `isVirus` is
  a self-descriptive boolean value.

Original field members:
* `x`
* `y`
* `id`
* `name`
* `color`
* `size`
* And many others. Some names are readable and remain unchanged, some are altered from update to update.

## Hooks

Hooks are nested in `window.agar.hooks` object.

### beforeTransform

### beforeDraw

### drawScore

### updateLeaderboard

Called when opcode 49 (FFA leaderboard update) is received.

Return value: if `true` then leaderboard is not drawn. Useful for replacing vanilla leaderboard UI with your own.

### dimensionsUpdated

Called when opcode 64 is received.

Input arguments:
* `minX`, `minY`, `maxX`, `maxY` -- same as in `window.agar.dimensions`.

Return value is ignored.
## Cell hooks

Cell hooks are nested in `window.agar.hooks` object.
These are called when rendering each cell.

### afterCellStroke

Input arguments:
* `cell` is a Cell object.

Return value is ignored.

### cellColor

Used to replace cell color.

Input arguments:
* `cell` is a Cell object.
* `old_color` is string value.

Return value is string.

### cellMassText

Used to replace cell mass text that is drawn under the cell name.

Input arguments:
* `cell` is a Cell object.
* `old_text` is string value.

Return value is string.

### cellMassTextScale

Used to make cell mass text bigger or smaller.

Input arguments:
* `cell` is a Cell object.
* `old_scale` is numeric value.

Return value is numeric value.

### cellSkin

Used to replace cell skin.

Input arguments:
* `cell` is a Cell object.
* `old_skin`. If a cell already has a skin, then `old_skin` is an image object, otherwise `old_skin` is `null`.

Return value:
* `null`.
* An `Image` object.

`window.agar.skinF` is same thing kept for backward compatibility.

### drawCellMass

Used to enable or disable drawing of cell mass.

Input arguments:
* `cell` is a Cell object.
* `old_draw` is boolean value.

Return value is boolean.

### skipCellDraw

Used to disable cell drawing.

Input arguments:
* `cell` is an Cell object.

Return value:
* `true` to disable cell drawing.
* `false`

## Examples

### Add a kawaii face to viruses

![Example screenshot](https://i.imgur.com/Bh3MkhA.png)

    image = new Image();
    image.crossOrigin = 'anonymous';
    image.src = 'http://i.imgur.com/V8EOXwT.png';
    window.agar.hooks.cellSkin = function(cell, old_skin) {
        if (old_skin) return old_skin;
        if (cell.isVirus) return image;
        return null;
    }