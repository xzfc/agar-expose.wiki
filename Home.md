# API

All exposed variables are nested in `window.agar` object.
Eg, `window.agar.myCells` is an array described below.
All variables supposed to be read only unless otherwise noted.

## `window.agar` members

* `allCells` is
  an object, in which keys are IDs of visible cell and values are cell objects (see «Cell object members» below).
* `myCells` is
  an array that contains IDs of player's cells.
* `agar.top` is
  an array that contains current leaderboard. Each array item is an object with `id` and `name` keys.
* `topTeams` is
  an array represents pie chart of team mode leaderboard.
  It was not tested for weeks, so I wonder if it still working.
* `ws` is
  an URI of current connected agar server.
  Example value is `"ws://37.187.163.130:1506"`.
* `dimensions` is
  an array of four elements that represents game field dimensions.
  Layout are `[minX, minY, maxX, maxY]`.
* `region` is
  an string that represents current region and game mode.
  It may lie to you if player has connected not using original game UI.
* `dommousescroll` is
  an Firefox specific event that binds by original client on `"DOMMouseScroll"`.
  Use case: call `document.removeEventListener` on it.
* `defaultSkin` — see «Skin object» section below.

## Cell object members

* `skin` — see «Skin object» section below.
* `isVirus`
  is self-descriptive boolean.

Also it contains original field members:
* `x`
* `y`
* `id`
* `name`
* `color`
* `size`
* And many other. Some of them have readable and persistent among game updates name, some does not.

## Skin object

It is broken now.

Skin is either `null`/`undefined` or an `Image` object.
It may have `big` boolean property.

It is write only value.