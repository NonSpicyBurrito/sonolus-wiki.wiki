Skin
===

A skin provides graphic elements to levels.

It must implement: thumbnail, texture, and data.


Thumbnail
---

Implement image resource of type **SkinThumbnail**


Texture
---

Implement image resource of type **SkinTexture**


Data
---

Implement JSON resource of type **SkinData**
```javascript
{
    "width": 512,
    "height": 512,
    "interpolation": false,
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
```

#### interpolation

Optional. If true, bilinear interpolation will be used for texture filtering.

When bilinear interpolation is used, necessary measures are required to protect against atlas bleeding.


#### sprite.id

Each ID has standardized semantic.\
This allows engine scripts to know roughly what graphical elements they are rendering, and allows skins to be shared across multiple engines.\
See https://github.com/NonSpicyBurrito/sonolus-wiki/wiki/Skin-Sprites