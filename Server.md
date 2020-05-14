Server
===

A server provides resources for client app to function.

Server must implement: levels, skins, effects, and backgrounds.

Pagination is supported. For example, 1st page of levels is provided by **/levels/page.0.json**\
It is recommended to have fewer than 20 entries per page.

Levels
---

Implement **/levels/page.\<n\>.json**
```javascript
{
    "pageCount": 1,
    "list": [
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
}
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

Implement **/skins/page.\<n\>.json**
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

Implement **/effects/page.\<n\>.json**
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

Implement **/backgrounds/page.\<n\>.json**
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