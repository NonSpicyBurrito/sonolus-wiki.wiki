Level
===

A level uses its scripted behavior with skins, effects, and backgrounds to create gameplay experience for players.

It must implement: options and level data.


Options
---

Implement **options.json**
```javascript
[
    {
        "name": "#NOTE_SPEED",
        "scope": "Bandori",
        "type": "slider",
        "def": 5,
        "min": 1,
        "max": 11,
        "step": 0.1,
        "display": "number"
    },
    {
        "name": "#STAGE_TILT",
        "scope": "Bandori",
        "type": "toggle",
        "def": 1
    },
    // More options
]
```

#### name

Common names starts with # and will be (not yet implemented) translated into client language when displayed.

Special common names will have its effect applied automatically.\
**#OFFSET**: Add offset (in milliseconds) between game time and background music time.
**#SPEED**: Change speed of background music.


#### scope

Option values are automatically saved and shared between all levels.\
When a saved value matching the scope and name exists, it will be recalled.

Without specifying a scope, option values will be saved only for this level.


#### type

Can be **slider** or **toggle**.\
Corresponding UI will be displayed.


#### def

Default value.


#### min

Minimum value.\
Only for **slider** type.


#### max

Maximum value.\
Only for **slider** type.


#### step

Value step.\
Only for **slider** type.


#### display

Can be **number** or **percentage**.\
Only for **slider** type.


Level Data
---

See https://github.com/NonSpicyBurrito/sonolus-wiki/wiki/Level-Data