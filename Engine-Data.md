Engine Data
===

Engine Data is implemented as JSON resource of type **EngineData**.

It contains: buckets, archetypes, scripts, and nodes.


Buckets
---

Optional.

A bucket represents a type of note and its judgment windows.\
Each note can be assigned to a bucket using Level Input block.\
At the result screen, judgment charts for buckets will be automatically generated.

Implemented as **buckets** key:
```javascript
{
    "buckets": [
        {
            "sprites": [
                {
                    "id": 1006,
                    "x": 0,
                    "y": 0,
                    "w": 2,
                    "h": 2,
                    "rotation": -90
                }
            ]
        },
        // Other buckets
    ],
    // Other level data
}
```

#### sprites

Sprites to represent this bucket.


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
            "input": true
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
If true, Sonolus will treat entities with this archetype to be a note, and will contribute to scoring.


Scripts
---

Scripts are abstractions of entity behaviors.\
A script is made of callback functions for different events.

Implemented as **scripts** key:
```javascript
{
    "scripts": [
        {
            "preprocess": {
                "index": 0,
                "order": 0
            },
            "spawnOrder": {
                "index": 0,
                "order": 0
            },
            "shouldSpawn": {
                "index": 0,
                "order": 0
            },
            "initialize": {
                "index": 1,
                "order": 0
            },
            "updateSequential": {
                "index": 2,
                "order": 0
            },
            "touch": {
                "index": 3,
                "order": 0
            },
            "updateParallel": {
                "index": 4,
                "order": 0
            },
            "terminate": {
                "index": 0,
                "order": 0
            }
        },
        // Other scripts
    ],
    // Other level data
}
```

All callbacks are optional.

#### index

Index of entry node in **nodes**.


#### order

Optional.
Execution order if callback is executed sequentially, default to 0.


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