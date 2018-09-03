# Maps &mdash; `map.js` and `generate_map.js`

These two files handle how maps are created and stored.

> for rendering maps, see `map_panel_manager.js`, under Game Engine.

## `map.js` &mdash; mother of all maps

The `Map` constructor returns a new map, complete with:

- `map_array`&mdash;the represented map as an array of ASCII characters

- `width` and `height`&mdash;the dimensions of the map, used for calculations

- `stringify()`&mdash;use this to get the map as a printable string (complete with newlines)

- `get_euclidean_distance()`&mdash;use this to get the distance between two points via the Pythagorean Theorem.

- `get_taxicab_distance()`&mdash;use this to get the distance between two points, [taxicab style](https://en.wikipedia.org/wiki/Taxicab_geometry)

- `get_sub_map()`&mdash;use this to get a small rectangle of the map, as a `Map`.

- `get_tile_pos()`&mdash;internal function

- `get_tile()`&mdash;use this to get a tile from the map

- `set_tile()`&mdash;use this to set a tile on the map to something else

- `set_special_tile()`&mdash;use this to add a special tile to the map

- `get_special_tile()`&mdash;use this to get a special tile from the map, if one is there

- `remove_special_tiles()`&mdash;use this to remove a special tile from the map

- `place_player()`&mdash;use this to place the player on the map. Note that you can set the player's position on the map (also known as teleportation).

- `move_up()`, `move_down()`, `move_left()`, `move_right()`&mdash;moves the player on the map, one square at a time

---

# Special tiles

Special tiles are represented by a `Special_tile` object. Each special tile will look something like this:

```javascript
var special_tile = {
    name: "name", /* the name of the special tile */
    action: function() {
        something_happens('blah', 'blah...');

        /* whatever you want happening when the player moves into the special tile */
    },
};
```

When the player moves into the special tile, `action()` is executed.

__Note:__ `action()` can contain several functions. Simply wrap them in something like this:

```javascript
function() {
    function_one();
    function_two(arguments);
},
```

---

`generate_map.js` contains methods for generating maps, such as a prison mine map.

If you want a blank map, `generate_blank_map()` has that covered.
