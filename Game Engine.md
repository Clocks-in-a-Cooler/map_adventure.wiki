# The game engine modules &mdash; `engine.js`, `event_handler.js`, `game_state.js`, `map_panel_manager.js`, and `scene_handler.js`

(yeah, that's a lot of files! but they work together!)

These files are found in the `javascript` folder of the repository.

I'll (briefly) talk about them here in alphabetical order.

> see also: Inventory

---

## `engine.js` &mdash; handling messages, logging, and save codes

`engine.js` holds notifications, which appear on the left side of the page. Every time `Engine.notify()` is called, a new message will be stacked on top of the old ones.

Logging is executed with the `Engine.log()` function. A boolean, `Engine._log` (note the underscore), is used to turn logging on during debugging and off while a player is playing. (Logging is a lag generator.)

Save codes, for the time being, are unused.

---

## `event_handler.js` &mdash; handling keyboard presses

`event_handler.js` basically turns the keyboard on when the player is on a map and off when a player is working through a scene.

(Failing to turn off the keyboard event listeners when a scene starts allows the player to move on the map during a scene, which is something that shouldn't be allowed.)

---

## `game_state.js` &mdash; tracking game progress, storing information, and starting and ending the game

`game_state.js` is the tracker&mdash;which maps are complete, starting the game, ending the game, and continuously updating.

Support for setting and tracking quests will be added in the future.

---

## `map_panel_manager.js` &mdash; rendering *maps*!

`map_panel_manager.js` renders map onto the map panel (that big square in the middle of the page). It takes a map, splits it into rows, highlights landmarks, and writes them to the map panel.

> for actually generating and interacting with maps, see Maps.

---

## `scene_handler.js` &mdash; handling scenes

A scene is a white box, on top of a translucent white overlay. To handle this, `scene_handler.js` first draws the overlay, then the scene box, and then fills the scene box in. It changes the scene by changing the text and buttons in the scene box (and leaves the rest alone.) Ending the scene means deleting the scene box and the overlay, so the player can go back to the map.

> if you're looking for how scenes are stored, see Scenes.