Server
===

A server provides resources for client app to function.

Server must implement: levels, skins, effects, and backgrounds.

Levels
---

Implement **/levels/list.json**
```javascript
[
    {
        "name": "redo",
        "title": "Redo",
        "artists": "Afterglow",
        "difficulty": 20,
        "cover": "url",
        "bgm": "url"
    },
    // More levels
]
```

#### name
Name of the level.\
Root will be at **/levels/\<name\>/**

#### cover
Cover image of the level.\
It can be a remote address.

#### bgm
Background music of the level.\
It can be a remote address.

Skins
---

Implement **/skins/list.json**
```javascript
[
    {
        "name": "bandori.1",
        "title": "Note Type 1",
        "subtitle": "Bandori"
    },
    // More skins
]
```

#### name
Name of the skin.\
Root will be at **/skins/\<name\>/**

Effects
---

Implement **/effects/list.json**
```javascript
[
    {
        "name": "bandori.1",
        "title": "SE Type 1",
        "subtitle": "Bandori"
    },
    // More effects
]
```

#### name
Name of the effect.\
Root will be at **/effects/\<name\>/**

Backgrounds
---

Implement **/backgrounds/list.json**
```javascript
[
    {
        "name": "scarlet",
        "title": "Scarlet - Ran Mitake",
        "subtitle": "Bandori"
    },
    // More backgrounds
]
```

#### name
Name of the background.\
Root will be at **/backgrounds/\<name\>/**