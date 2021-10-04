Server
===

A server provides endpoints and resources for Sonolus to function.

Server must implement: info, level list, level info, skin list, skin info, background list, background info, effect list, effect info, particle list, particle info, engine list, and engine info.


Header
---

Additional HTTP response headers can be returned on all endpoints to provide global information about the server.

#### Sonolus-Version

Optional (recommended), supported Sonolus version.\
If specified, players with unsupported Sonolus versions will not be able to play on the server.


Localization, Search, and Pagination
---

Localization, search and pagination are provided (when applicable) using query parameters ``localization``, ``keywords``, and ``page``\
For example: ``/levels/list?localization=en&page=0&keywords=Redo``

It is recommended to localize your content depending on client localization, and have fewer than 20 entries per page.


Infinite Pagination
---

When a value of `-1` is returned for `pageCount`, it is treated as infinite pagination and client will change behavior accordingly. 


Item Versions
---
Each item type has a version number that's currently supported by Sonolus.\
Items with incompatible version numbers cannot be used.

|Type|Current Version|
|---|---|
|Level|1|
|Skin|2|
|Background|2|
|Effect|2|
|Particle|1|
|Engine|4|


Info
---

Implement ``/info``
```javascript
{
    "levels": [
        level, // See Level List section
        // More levels
    ],
    "skins": [
        skin, // See Skin List section
        // More skins
    ],
    "backgrounds": [
        background, // See Background List section
        // More backgrounds
    ],
    "effects": [
        effect, // See Effect List section
        // More effects
    ],
    "particles": [
        particle, // See Particle List section
        // More particles
    ],
    "engines": [
        engine, // See Engine List section
        // More engines
    ],
}
```


Level List
---

Implement ``/levels/list``
```javascript
{
    "pageCount": 1,
    "items": [
        {
            "name": "89.EX",
            "version": 1,
            "rating": 27,
            "engine": engine, // See Engine List section
            "useSkin": {
                "useDefault": false,
                "item": skin, // See Skin List section
            },
            "useBackground": {
                "useDefault": false,
                "item": background, // See Background List section
            },
            "useEffect": {
                "useDefault": false,
                "item": effect, // See Effect List section
            },
            "useParticle": {
                "useDefault": false,
                "item": particle, // See Particle List section
            },
            "title": "Redo",
            "artists": "Afterglow",
            "author": "BanG Dream! Girls Band Party!",
            "cover": SRL,
            "bgm": SRL,
            "data": SRL
        },
        // More levels
    ]
}
```

#### use*.useDefault

If true (recommended), default resource specified by the engine will be used.


Level Details
---

Implement **/levels/\<name\>**
```javascript
{
    "item": level, // See Level List section
    "description": "...",
    "recommended": [
        level, // See Level List section
        // More recommended levels 
    ]
}
```


Skin List
---

Implement **/skins/list**
```javascript
{
    "pageCount": 1,
    "items": [
        {
            "name": "classic",
            "version": 2,
            "title": "Classic",
            "subtitle": "Sonolus",
            "author": "Sonolus",
            "thumbnail": SRL,
            "data": SRL,
            "texture": SRL
        },
        // More skins
    ]
}
```


Skin Details
---

Implement **/skins/\<name\>**
```javascript
{
    "item": skin, // See Skin List section
    "description": "...",
    "recommended": [
        skin, // See Skin List section
        // More recommended skins 
    ]
}
```


Background List
---

Implement **/backgrounds/list**
```javascript
{
    "pageCount": 1,
    "items": [
        {
            "name": "darkblue",
            "version": 2,
            "title": "Dark Blue",
            "subtitle": "Sonolus",
            "author": "Sonolus",
            "thumbnail": SRL,
            "data": SRL,
            "image": SRL,
            "configuration": SRL
        },
        // More backgrounds
    ]
}
```


Background Details
---

Implement **/backgrounds/\<name\>**
```javascript
{
    "item": background, // See Background List section
    "description": "...",
    "recommended": [
        background, // See Background List section
        // More recommended backgrounds
    ]
}
```


Effect List
---

Implement **/effects/list**
```javascript
{
    "pageCount": 1,
    "items": [
        {
            "name": "bandori.1",
            "version": 2,
            "title": "SE Type 1",
            "subtitle": "BanG Dream! Girls Band Party!",
            "author": "Sonolus",
            "thumbnail": SRL,
            "data": SRL
        },
        // More effects
    ]
}
```


Effect Details
---

Implement **/effects/\<name\>**
```javascript
{
    "item": effect, // See Effect List section
    "description": "...",
    "recommended": [
        effect, // See Effect List section
        // More recommended effects
    ]
}
```


Particle List
---

Implement **/particles/list**
```javascript
{
    "pageCount": 1,
    "items": [
        {
            "name": "classic",
            "version": 1,
            "title": "Classic",
            "subtitle": "Sonolus",
            "author": "Sonolus",
            "thumbnail": SRL,
            "data": SRL,
            "texture": SRL
        },
        // More particles
    ]
}
```


Particle Details
---

Implement **/particles/\<name\>**
```javascript
{
    "item": particle, // See Particle List section
    "description": "...",
    "recommended": [
        particle, // See Particle List section
        // More recommended particles
    ]
}
```


Engine List
---

Implement **/engines/list**
```javascript
{
    "pageCount": 1,
    "items": [
        {
            "name": "bandori.classic",
            "version": 4,
            "title": "Bandori",
            "subtitle": "BanG Dream! Girls Band Party!",
            "author": "Sonolus",
            "thumbnail": SRL,
            "data": SRL,
            "configuration": SRL,
            "skin": skin, // See Skin List section
            "background": background, // See Background List section
            "effect": effect, // See Effect List section
            "particle": particle // See Particle List section
        },
        // More engines
    ]
}
```

#### skin, background, effect, and particle

Recommended resources to be used with the engine.


Engine Details
---

Implement **/engines/\<name\>**
```javascript
{
    "item": engine, // See Engine List section
    "description": "...",
    "recommended": [
        engine, // See Engine List section
        // More recommended engines
    ]
}
```