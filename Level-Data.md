Level Data
===

Level Data is implemented in **level.json** of each level.

It contains: configuration, entities, archetypes, scripts, and nodes.


Configuration
---

Configurations for various UI elements during level gameplay.

Implemented as **configuration** key:
```javascript
{
    "configuration": {
        "menu": {
            "position": {
                "anchor": {
                    "x": 1,
                    "y": 1
                },
                "pivot": {
                    "x": 1,
                    "y": 1
                }
            }
        },
        "score": {
            "position": {
                "anchor": {
                    "x": 0,
                    "y": 1
                },
                "pivot": {
                    "x": 0,
                    "y": 1
                }
            },
            "text": {
                "horizontal": "left",
                "vertical": "top"
            }
        },
        "combo": {
            "position": {
                "anchor": {
                    "x": 0.9,
                    "y": 0.5
                },
                "pivot": {
                    "x": 0.5,
                    "y": 0.5
                }
            }
        },
        "judgement": {
            "position": {
                "anchor": {
                    "x": 0.5,
                    "y": 0.25
                },
                "pivot": {
                    "x": 0.5,
                    "y": 0
                }
            },
            "text": {
                "horizontal": "center",
                "vertical": "bottom"
            }
        }
    },
    // Other level data
}
```


Entities
---

Entities are the fundamental objects in a level.\
An entity can execute some logic each frame, and in turn achieve tasks such as rendering graphics, playing audios, accepting player inputs, etc.

Each entity is derived from an archetype.

Implemented as **entities** key:
```javascript
{
    "entities": [
        {
            "archetype": 0
            "data": {
                "index": 0,
                "values": [
                    3.8394736842105264,
                    -2
                ]
            }
        },
        // Other entities
    ],
    // Other level data
}
```

#### archetype

Index of its archetype in **archetypes**.


#### data

Optional.


Archetypes
---

Archetypes are abstractions of entities.\
An archetype has a script that defines its behavior when events happen, and input configurations to control which inputs to receive and how.

Each archetype can have multiple entities derived from it while having different data.

Implemented as **archetypes** key:
```javascript
{
    "archetypes": [
        {
            "script": 0,
            "data": {
                "index": 0,
                "values": [
                    0,
                    1
                ]
            }
            "input": {
                "activations": [
                    "tap"
                ],
                "terminations": [
                    "auto"
                ]
            }
        },
        // Other archetypes
    ],
    // Other level data
}
```

#### script

Index of script in **scripts**.


#### data

Optional.


#### input

Optional.


#### input.activations

Allowed activation methods in order.

Possible values:\
**auto**: activate automatically.\
**touch**: activate with satisfied touch.\
**tap**: activate with satisfied tap.


#### input.terminations

Allowed termination methods in order.

Possible values:\
**auto**: terminate automatically.\
**release**: terminate with satisfied release of occupied touch.\
**flick**: terminate with satisfied directional movement of occupied touch.


Scripts
---

Scripts are abstractions of entity behaviors.\
A script is made of callback functions for different events.

Implemented as **scripts** key:
```javascript
{
    "entities": [
        {
            "shouldSpawn": 0,
            "initialize": 1,
            "updateSequential": 2,
            "canActivateAuto": 3,
            "canActivateTouch": 4,
            "canActivateTap": 5,
            "activate": 6,
            "canTerminateAuto": 7,
            "canTerminateRelease": 8,
            "canTerminateFlick": 9,
            "terminate": 10,
            "touch": 11,
            "updateParallel": 12
        },
        // Other entities
    ],
    // Other level data
}
```

All callbacks are optional.\
Callback value is the index of entry node in **nodes**.


Nodes
---

Nodes are basic instructions for Sonolus to interpret and execute, similar to assembly.

Implemented as **nodes** key:
```javascript
{
    "nodes": [
        {
            "func": "Multiply",
            "args": [
                1,
                1
            ]
        },
        {
            "value": 4.2
        },
        // Other nodes
    ],
    // Other level data
}
```

A node can represent a function call or a value.


#### func

Function name.\
See https://github.com/NonSpicyBurrito/sonolus-wiki/wiki/Node-Functions


#### args

Indexes of argument nodes in **nodes**.