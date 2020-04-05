Server
===

A Sonolus server provides resources for client app to function.

Server must implement: levels, skins, effects, and backgrounds.

You can change which server address Sonolus app connects to.

Levels
---

Implement **/levels/list.json**
```javascript
[
    {
        "name": "redo", // Root of this level will be "/levels/redo/"
        "title": "Redo",
        "artists": "Afterglow",
        "difficulty": 20,
        "cover": "url", // Can be a remote address
        "bgm": "url", // Can be a remote address
    },
    // More levels
]
```

Skins
---

Implement **/skins/list.json**
```javascript
[
    {
        "name": "bandori.1", // Root of this skin will be "/skins/bandori.1/"
        "title": "Note Type 1",
        "subtitle": "Bandori", 
    },
    // More skins
]
```

Effects
---

Implement **/effects/list.json**
```javascript
[
    {
        "name": "bandori.1", // Root of this skin will be "/effects/bandori.1/"
        "title": "SE Type 1",
        "subtitle": "Bandori", 
    },
    // More effects
]
```

Backgrounds
---

Implement **/backgrounds/list.json**
```javascript
[
    {
        "name": "scarlet", // Root of this background will be "/backgrounds/scarlet/"
        "title": "Scarlet - Ran Mitake",
        "subtitle": "Bandori", 
    },
    // More backgrounds
]
```