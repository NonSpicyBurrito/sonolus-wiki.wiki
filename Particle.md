Particle
===

A particle provides particle effect elements to levels.

It must implement: thumbnail, texture, and data.


Thumbnail
---

Implement image resource of type **ParticleThumbnail**


Texture
---

Implement image resource of type **ParticleTexture**


Data
---

Implement JSON resource of type **ParticleData**
```javascript
{
    "width": 512,
    "height": 512,
    "interpolation": true,
    "sprites": [
        {
            "x": 1,
            "y": 1,
            "w": 128,
            "h": 128
        },
        // More particle sprites
    ],
    "effects": [
        {
            "id": 110001,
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
            },
            "groups": [
                {
                    "count": 1,
                    "particles": [
                        {
                            "sprite": 0,
                            "color": "#fff",
                            "start": 0,
                            "duration": 1,
                            "x": {},
                            "y": {},
                            "w": {
                                "to": {
                                    "c": 1
                                },
                                "ease": "OutCubic"
                            },
                            "h": {
                                "to": {
                                    "c": 1
                                },
                                "ease": "OutCubic"
                            },
                            "r": {},
                            "a": {
                                "from": {
                                    "c": 1
                                }
                            }
                        },
                        // More particles
                    ]
                },
                // More particle effect groups
            ]
        },
        // More particle effects
    ]
}
```

#### interpolation

Optional. If true, bilinear interpolation will be used for texture filtering.

When bilinear interpolation is used, necessary measures are required to protect against atlas bleeding.


#### effect.id

Each ID has standardized semantic.\
This allows engine scripts to know roughly what animated elements they are playing, and allows particle effects to be shared across multiple engines.\
See https://github.com/NonSpicyBurrito/sonolus-wiki/wiki/Particle-Effects


#### effect.transform

Transforming input coordinates using **transformation expressions**.


#### effect.group

A group of particles.

Each group has its own set of random variables for **transformation expressions**, and they are shared among its particles.


#### effect.group.particle

**x**, **y**, **w**, **h**, **r**, **a** are properties of the particle.


#### effect.group.particle.\<property\>.from

**Transformation expression** of the starting value for this property.


#### effect.group.particle.\<property\>.to

**Transformation expression** of the ending value for this property.


#### effect.group.particle.\<property\>.ease

Easing type for this property.


Transformation Expression
---

Transformation expression takes in a set of input values, and outputs a single value.

For example:
```javascript
{
    "c": -1,
    "r1": 2
}
```
It is the same as mathematical expression ``c * -1 + r1 * 2``, and can be computed given value of ``c`` and ``r1``.

The following inputs are available:
|input|value|
|---|---|
|c|constant, equals to 1|
|x1|x1*|
|y1|y1*|
|x2|x2*|
|y2|y2*|
|x3|x3*|
|y3|y3*|
|x4|x4*|
|y4|y4*|
|r1|random number in range [0, 1)|
|sinr1|sin of ``2 * PI * r1``|
|cosr1|cos of ``2 * PI * r1``|
|r2|random number in range [0, 1)|
|...|...|
|cosr4|cos of ``2 * PI * r4``|

* Only available in transform.