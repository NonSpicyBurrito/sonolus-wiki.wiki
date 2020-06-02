Effect
===

An effect provides audio elements to levels.

It must implement: thumbnail, effect data, and clips


Thumbnail
---

Implement **thumbnail.png**


Effect Data
---

Implement **effect.json**
```javascript
{
    "clips": [
        {
            "id": 1,
            "name": "perfect.mp3"
        },
        // More clips
    ]
}
```

#### clip.id

Each ID has (not yet implemented) standardized semantic.\
This allows level scripts to know roughly what audio elements they are playing, and allows effects to be shared across multiple levels.