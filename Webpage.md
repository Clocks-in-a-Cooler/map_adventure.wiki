# The Webpage itself &mdash; `index.html`

## `<div id="messages">`, aka `message_panel`, the Messages area

This section is for messages. Each message will be stacked on top of the previous one, for a maximum of ten messages.

Updating this part is the `Engine.notify()` function.

## `<div id="inventory">`, aka `inventory`, the Inventory panel

This section displays what's in the player's inventory. Each item is displayed as a box with the name of the item, and the number of items.

## `<div id="map_panel">`, aka `map_panel`, the Map area

This section of the page is where the map will go. The map is a grid of grey ASCII characters. The player is represented with a black § character. Landmarks are also black.