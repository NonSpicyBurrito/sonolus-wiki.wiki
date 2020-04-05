Skin
===

A skin provides graphic elements to levels.

It must implement: texture and skin data.


Texture
---

Implement **texture.png**


Skin Data
---

Implement **skin.json**
```javascript
{
    "width": 512,
    "height": 512,
    "sprites": [
        {
            "id": 0,
            "x": 0,
            "y": 0,
            "w": 128,
            "h": 128
        },
        // More sprites
    ]
}