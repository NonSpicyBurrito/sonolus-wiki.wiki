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
        "cover": "https://...",
        "bgm": "https://..."
    },
    // More levels
]
```

#### name
Root will be at **/levels/\<name\>/**

#### cover
Cover image.\
It can be a remote address.

#### bgm
Background music.\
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
Root will be at **/backgrounds/\<name\>/**