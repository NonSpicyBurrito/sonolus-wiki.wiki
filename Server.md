Server
===

A server provides resources for client app to function.

Server must implement: levels, skins, effects, backgrounds, and particles.


Search and Pagination
---

Search and pagination of lists are done using query parameters **search** and **page**\
For example: **/levels/list.json?page=0&search=Redo**

It is recommended to have fewer than 20 entries per page.


Levels
---

Implement **/levels/list.json**
```javascript
{
    "pageCount": 1,
    "list": [
        {
            "title": "Redo",
            "artists": "Afterglow",
            "cover": "https://...",
            "bgm": "https://...",
            "difficulties": [
                {
                    "name": "redo",
                    "rating": 20
                },
                // More difficulties
            ]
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