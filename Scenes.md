# Scenes format

> for handling scenes, see `scene_handler.js` in Game Engine

A scene needs to be in the correct format for the scene handler to interpret it properly.

A scene looks something like this:

```javascript
example_scene = {
    'title': 'the title of the scene',

    'start': { /* the starting part of the scene */
        'text': 'text to display for the starting part of the scene',

        'loot': {/* things the player can get from seeing this scene */
            'cucumber seeds': { //just use the name of the item
                min: 5, //at least five
                max: 10, //at most ten
                chance: 0.75, //75% chance of seeing it. You can set this to 1 for a guaranteed chance.
            },

            'tomatoes': { //and so on, for each item
                min: 1,
                max: 1,
                chance: 0.01,
            },
        },

        'buttons': {
            'end the scene': 'end', //if you want to end the scene, use 'end'
            'next_scene': {
                'one': 0.4,
                'two': 0.6,
                /* otherwise, use the name of the next part(s) and the chance of getting them. plase make sure the chances add up to 1 */
            }
        },
    },

    'one': {
        //and so on, for each part of the scene
    },

    'two': {
        //blah blah blah...
    }
}
```