Effect
===

An effect provides audio elements to levels.

It must implement: effect data and clips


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