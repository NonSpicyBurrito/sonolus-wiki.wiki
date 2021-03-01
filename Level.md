Level
===

A level provides a list of entities and powered by scripted behavior in engine, with skin, effect, background and particle, to create gameplay experience for players.

It must implement: cover, bgm, and data.


Cover
---

Implement image resource of type **LevelCover**


BGM
---
Implement audio resource of type **LevelCover**


Data
---

Implement JSON resource of type **LevelData**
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

Entities are the fundamental objects in a level.\
An entity can execute some logic each frame, and in turn achieve tasks such as rendering graphics, playing audios, accepting player inputs, etc.

Each entity is derived from an archetype.

#### entity.archetype

Index of its archetype in **archetypes** of engine data.


#### entity.data

Optional.