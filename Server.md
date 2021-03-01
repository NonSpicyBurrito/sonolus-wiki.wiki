Server
===

A server provides endpoints and resources for Sonolus to function.

Server must implement: info, level list, level details, skin list, background list, effect list, particle list, and engine list.


Localization, Search, and Pagination
---

Localization, search and pagination are provided (when applicable) using query parameters ``localization``, ``keywords``, and ``page``\
For example: ``/levels/list?localization=en&page=0&search=Redo``

It is recommended to localize your content depending on client localization, and have fewer than 20 entries per page.


Level List
---

Implement ``/levels/list``
```javascript
{
    "pageCount": 1,
    "list": [
        {
            "name": "89.EX",
            "rating": 27,
            "engine": engineInfo, // See Engine List section
            "useSkin": {
                "useDefault": false,
                "skin": skinInfo, // See Skin List section
            },
            "useBackground": {
                "useDefault": false,
                "background": backgroundInfo, // See Background List section
            },
            "useEffect": {
                "useDefault": false,
                "effect": effectInfo, // See Effect List section
            },
            "useParticle": {
                "useDefault": false,
                "particle": particleInfo, // See Particle List section
            },
            "title": "Redo",
            "artists": "Afterglow",
            "author": "BanG Dream! Girls Band Party!",
            "cover": SRL,
            "bgm": SRL,
            "data": SRL
        },
        // More level infos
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
    ...levelInfo, // See Level List section
    description: "...",
    recommended: [
        levelInfo, // See Level List section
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
    "list": [
        {
            "name": "classic",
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


Backgrounds
---

Implement **/backgrounds/list**
```javascript
{
    "pageCount": 1,
    "list": [
        {
            "name": "darkblue",
            "title": "Dark Blue",
            "subtitle": "Sonolus",
            "author": "Sonolus",
            "thumbnail": SRL,
            "data": SRL,
            "image": SRL
        },
        // More backgrounds
    ]
}
```


Effects
---

Implement **/effects/list**
```javascript
{
    "pageCount": 1,
    "list": [
        {
            "name": "bandori.1",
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


Particles
---

Implement **/particles/list**
```javascript
{
    "pageCount": 1,
    "list": [
        {
            "name": "classic",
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


Engines
---

Implement **/skins/list**
```javascript
{
    "pageCount": 1,
    "list": [
        {
            "name": "bandori.classic",
            "title": "Bandori",
            "subtitle": "BanG Dream! Girls Band Party!",
            "author": "Sonolus",
            "thumbnail": SRL,
            "data": SRL,
            "configuration": SRL,
            "skin": skinInfo, // See Skin List section
            "background": backgroundInfo, // See Background List section
            "effect": effectInfo, // See Effect List section
            "particle": particleInfo // See Particle List section
        },
        // More engines
    ]
}
```