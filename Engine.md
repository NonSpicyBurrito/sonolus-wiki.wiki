Engine
===

An engine provides scripted behaviors to levels.

It must implement: thumbnail, data, and configuration.


Thumbnail
---

Implement image resource of type **EngineThumbnail**


Data
---

Implement JSON resource of type **EngineData**

See https://github.com/NonSpicyBurrito/sonolus-wiki/wiki/Engine-Data for more information.


Configuration
---

Implement JSON resource of type **EngineConfiguration**
```javascript
{
    "options": [
        {
            "name": "#NOTE_SPEED",
            "standard": false,
            "scope": "Bandori",
            "type": "slider",
            "def": 5,
            "min": 1,
            "max": 11,
            "step": 0.1,
            "display": "number"
        },
        {
            "name": "#STAGE_TILT",
            "scope": "Bandori",
            "type": "toggle",
            "def": 1
        },
        // More options
    ],
    "ui": {
        "scope": "Bandori",
        "primaryMetric": "arcade",
        "secondaryMetric": "life",
        "menuVisibility": {
            "scale": 1,
            "alpha": 1
        },
        "judgmentVisibility": {
            "scale": 1,
            "alpha": 1
        },
        "comboVisibility": {
            "scale": 1,
            "alpha": 1
        },
        "primaryMetricVisibility": {
            "scale": 1,
            "alpha": 1
        },
        "secondaryMetricVisibility": {
            "scale": 1,
            "alpha": 1
        },
        "judgmentAnimation": {
            "scale": {
                "from": 1,
                "to": 1,
                "duration": 0,
                "ease": "Linear"
            },
            "alpha": {
                "from": 1,
                "to": 0,
                "duration": 0.2,
                "ease": "InQuart"
            }
        },
        "comboAnimation": {
            "scale": {
                "from": 1.2,
                "to": 1,
                "duration": 0.2,
                "ease": "InBack"
            },
            "alpha": {
                "from": 1,
                "to": 1,
                "duration": 0,
                "ease": "Linear"
            }
        },
        "judgmentErrorStyle": "arrowDown",
        "judgmentErrorPlacement": "both",
        "judgmentErrorMin": 20
    }
}
```

#### option.name

Standardized option names starts with # and will be translated into client language when displayed.\
See https://github.com/NonSpicyBurrito/sonolus-wiki/wiki/Option-Names for more information.

Special common names will have its effect applied automatically.\
**#SPEED**: Change speed of background music.


#### option.standard

Whether this option is considered as a standard option.

A standard option, when changed to other than default value, will significantly alter the level's gameplay and is considered not the intended way to play this level.\
When a standard option is changed to other than default value, it will be stated in the end result screen.


#### option.scope

Option values are automatically saved and shared between all levels.\
When a saved value matching the scope and name exists, it will be recalled.

Without specifying a scope, option values will be saved only for this level.


#### option.type

Can be **slider** or **toggle**.\
Corresponding UI will be displayed.


#### option.def

Default value.


#### option.min

Minimum value.\
Only for **slider** type.


#### option.max

Maximum value.\
Only for **slider** type.


#### option.step

Value step.\
Only for **slider** type.


#### option.display

Only for **slider** type.

Can be **number** or **percentage**.\
Only for **slider** type.


#### ui.scope

UI values are automatically saved and shared between all engines.\
When a saved value matching the scope exists, it will be recalled.

Without specifying a scope, UI values will be saved only for this engine.


#### ui.primaryMetric

Can be **arcade**, **accuracy**, **life**, **perfectRate**, or **errorHeatmap**.\
Corresponding metric will be displayed.


#### ui.secondaryMetric

Can be **arcade**, **accuracy**, **life**, **perfectRate**, or **errorHeatmap**.\
Corresponding metric will be displayed.


#### ui.judgmentErrorStyle

Can be **none**, **plus**, **minus**, or **arrow**/**triangle** variations of four directions (for example **arrowDown**).


#### ui.judgmentErrorPlacement

Can be **both**, **left**, or **right**.