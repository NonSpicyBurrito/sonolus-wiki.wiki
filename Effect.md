Effect
===

An effect provides audio elements to levels.

It must implement: thumbnail, data, and clips.


Thumbnail
---

Implement image resource of type **EffectThumbnail**


Data
---

Implement JSON resource of type **EffectData**
```javascript
{
    "clips": [
        {
            "id": 1,
            "clip": SRL
        },
        // More clips
    ]
}
```

#### clip.id

Each ID has (not yet implemented) standardized semantic.\
This allows level scripts to know roughly what audio elements they are playing, and allows effects to be shared across multiple levels.


Clip
---

Implement audio resource of type **EffectClip**