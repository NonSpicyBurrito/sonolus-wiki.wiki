Background
===

A background provides background graphical element to levels.

It must implement: thumbnail, image, and data.


Thumbnail
---

Implement image resource of type **BackgroundThumbnail**


Image
---

Implement image resource of type **BackgroundImage**


Background Data
---

Implement JSON resource of type **BackgroundData**
```javascript
{
    "aspectRatio": 1.33134,
    "fit": "height",
    "color": "#000"
}
```

#### fit

Optional.

Can be **width**, **height**, **contain**, or **cover**.