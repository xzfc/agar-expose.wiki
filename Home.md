# API

All exposed variables are nested in `window.agar` object.
Eg, `window.agar.myCells` is an array described below.
All variables supposed to be read only unless otherwise noted.

## `window.agar` members

* `allCells` is
  an object that contains all visible cells.
  Keys are cell IDs, and values are cell objects (see «Cell object members» below).
* `myCells` is
  an array that contains IDs of player's cells.
  Note that it can contain IDs of dead cells, so you need to check ID's presence inside of `allCells`.
* `top` is
  an array that contains current leaderboard. Each array item is an object with `id` and `name` keys.
* `topTeams` is
  an array represents pie chart of team mode leaderboard.
* `ws` is
  an URI of current connected agar server.
  Example value is `"ws://37.187.163.130:1506"`.
* `dimensions` is
  an array of four elements that represents game field dimensions.
  Layout are `[minX, minY, maxX, maxY]`.
* `region` is
  an string that represents current region and game mode.
  It may lie to you if player has connected not using original game UI.
  Example value is `"EU-London:experimental"`.
* `dommousescroll` is
  an Firefox specific event listener that binds by original client on `"DOMMouseScroll"`.
  Use case: call `document.removeEventListener()` on it.
* `defaultSkin` — see «Skin object» section below.
* `rawViewport` is an object with keys `x`, `y` and `scale`. Means that `allCells` contains all cells that intersects with rectangle `x ± 1024/scale` by X and `y ± 600/scale` by Y.
* `minScale` is an writeable numeric value. Default value is `1`. Set less than `1` to allow zoom out further.

## Cell object members

Field members added by Expose:
* `skin` — see «Skin object» section below.
* `isVirus`
  is self-descriptive boolean.

Original field members:
* `x`
* `y`
* `id`
* `name`
* `color`
* `size`
* And many other. Some of them have readable and persistent among game updates names, some does not.

## Skin object

Skin is either `null`/`undefined` or an `Image` object.

Make sure to set `image.crossOrigin='anonymous'`.

It may have `big` boolean property.

It is write only value.