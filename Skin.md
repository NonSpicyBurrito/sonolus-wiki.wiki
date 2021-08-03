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
            "h": 128,
            "transform": {
                "x1": {
                    "x1": 1
                },
                "y1": {
                    "y1": 1
                },
                "x2": {
                    "x2": 1
                },
                "y2": {
                    "y2": 1
                },
                "x3": {
                    "x3": 1
                },
                "y3": {
                    "y3": 1
                },
                "x4": {
                    "x4": 1
                },
                "y4": {
                    "y4": 1
                }
            }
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


#### sprite.transform

Transforming sprite coordinates using **transformation expressions**.


Transformation Expression
---

Transformation expression takes in a set of input values, and outputs a single value.

For example:
```javascript
{
    "x1": -1,
    "x2": 2
}
```
It is the same as mathematical expression ``x1 * -1 + x2 * 2``, and can be computed given value of ``x1`` and ``x2``.

The following inputs are available:
|input|value|
|---|---|
|x1|x1|
|y1|y1|
|x2|x2|
|y2|y2|
|x3|x3|
|y3|y3|
|x4|x4|
|y4|y4|