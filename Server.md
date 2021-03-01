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


Skins
---

Implement **/skins/list.json**
```javascript
{
    "pageCount": 1,
    "list": [
        {
            "name": "bandori.1",
            "title": "Note Type 1",
            "subtitle": "Bandori"
        },
        // More skins
    ]
}
```

#### name
Root will be at **/skins/\<name\>/**


Effects
---

Implement **/effects/list.json**
```javascript
{
    "pageCount": 1,
    "list": [
        {
            "name": "bandori.1",
            "title": "SE Type 1",
            "subtitle": "Bandori"
        },
        // More effects
    ]
}
```

#### name
Root will be at **/effects/\<name\>/**


Backgrounds
---

Implement **/backgrounds/list.json**
```javascript
{
    "pageCount": 1,
    "list": [
        {
            "name": "scarlet",
            "title": "Scarlet - Ran Mitake",
            "subtitle": "Bandori"
        },
        // More backgrounds
    ]
}
```

#### name
Root will be at **/backgrounds/\<name\>/**


Particles
---

Implement **/particles/list.json**
```javascript
{
    "pageCount": 1,
    "list": [
        {
            "name": "bandori.1",
            "title": "Effect Type 1",
            "subtitle": "Bandori"
        },
        // More particles
    ]
}
```

#### name
Root will be at **/particles/\<name\>/**