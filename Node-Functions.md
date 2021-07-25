Node Functions
===

If unspecified, function returns 0.


Execute
---

Execute expressions.

|Argument|Description|
|---|---|
|expr...|expressions|

Return result of the last expression.


Execute0
---

Execute expression and return 0.\
This is intended to only be used by optimization system.

|Argument|Description|
|---|---|
|expr|expression|


If
---

|Argument|Description|
|---|---|
|cond|condition|
|true|value if condition is true|
|false|value if condition is false|


Switch
---

|Argument|Description|
|---|---|
|cond|condition|
|case_1|case 1 value|
|expr_1|expression if cond equals to case_1|
|...|more cases|

Return value of executed branch, 0 if default.


SwitchWithDefault
---

|Argument|Description|
|---|---|
|cond|condition|
|case_1|case 1 value|
|expr_1|expression if cond equals to case_1|
|...|more cases|
|expr_def|expression for default case|

Return value of executed branch.


SwitchInteger
---

|Argument|Description|
|---|---|
|cond|condition|
|expr_1|expression if cond equals to 1|
|...|more cases|

Return value of executed branch, 0 if default.


SwitchIntegerWithDefault
---

|Argument|Description|
|---|---|
|cond|condition|
|expr_1|expression if cond equals to 1|
|...|more cases|
|expr_def|expression for default case|

Return value of executed branch.


While
---

Repeatedly execute expressions until condition is false.

|Argument|Description|
|---|---|
|cond|condition|
|expr...|expressions|


Add
---

|Argument|Description|
|---|---|
|expr...|expressions|


Subtract
---

|Argument|Description|
|---|---|
|expr...|Expressions|


Multiply
---

|Argument|Description|
|---|---|
|expr...|expressions|


Divide
---

|Argument|Description|
|---|---|
|expr...|expressions|


Mod
---

|Argument|Description|
|---|---|
|expr...|expressions|


Power
---

|Argument|Description|
|---|---|
|expr...|Expressions|


Log
---

|Argument|Description|
|---|---|
|expr|expression|

Return natural log of the expression.


Equal
---

|Argument|Description|
|---|---|
|a|expression to compare|
|b|expression to compare|


NotEqual
---

|Argument|Description|
|---|---|
|a|expression to compare|
|b|expression to compare|


Greater
---

|Argument|Description|
|---|---|
|a|expression to compare|
|b|expression to compare|


GreaterOr
---

|Argument|Description|
|---|---|
|a|expression to compare|
|b|expression to compare|


Less
---

|Argument|Description|
|---|---|
|a|expression to compare|
|b|expression to compare|


LessOr
---

|Argument|Description|
|---|---|
|a|expression to compare|
|b|expression to compare|


And
---

|Argument|Description|
|---|---|
|expr...|expressions|


Or
---

|Argument|Description|
|---|---|
|expr...|expressions|


Not
---

|Argument|Description|
|---|---|
|expr|expression|

Return 0 if true, 1 if false.


Min
---

|Argument|Description|
|---|---|
|a|expression to compare|
|b|expression to compare|


Max
---

|Argument|Description|
|---|---|
|a|expression to compare|
|b|expression to compare|


Abs
---

|Argument|Description|
|---|---|
|expr|expression|


Sign
---

|Argument|Description|
|---|---|
|expr|expression|


Ceil
---

|Argument|Description|
|---|---|
|expr|expression|


Floor
---

|Argument|Description|
|---|---|
|expr|expression|


Round
---

|Argument|Description|
|---|---|
|expr|expression|


Frac
---

|Argument|Description|
|---|---|
|expr|expression|


Trunc
---

|Argument|Description|
|---|---|
|expr|expression|


Degree
---

|Argument|Description|
|---|---|
|expr|expression|


Radian
---

|Argument|Description|
|---|---|
|expr|expression|


Sin
---

|Argument|Description|
|---|---|
|expr|expression|


Cos
---

|Argument|Description|
|---|---|
|expr|expression|


Tan
---

|Argument|Description|
|---|---|
|expr|expression|


Sinh
---

|Argument|Description|
|---|---|
|expr|expression|


Cosh
---

|Argument|Description|
|---|---|
|expr|expression|


Tanh
---

|Argument|Description|
|---|---|
|expr|expression|


Arcsin
---

|Argument|Description|
|---|---|
|expr|expression|


Arccos
---

|Argument|Description|
|---|---|
|expr|expression|


Arctan
---

|Argument|Description|
|---|---|
|expr|expression|


Arctan2
---

|Argument|Description|
|---|---|
|y|y|
|x|x|


Clamp
---

|Argument|Description|
|---|---|
|x|value|
|a|minimum|
|b|maximum|


Lerp
---

|Argument|Description|
|---|---|
|a|minimum|
|b|maximum|
|x|value|


LerpClamped
---

|Argument|Description|
|---|---|
|a|minimum|
|b|maximum|
|x|value|


Unlerp
---

|Argument|Description|
|---|---|
|a|minimum|
|b|maximum|
|x|value|


UnlerpClamped
---

|Argument|Description|
|---|---|
|a|minimum|
|b|maximum|
|x|value|


Remap
---

|Argument|Description|
|---|---|
|a|from minimum|
|b|from maximum|
|c|to minimum|
|d|to maximum|
|x|value|


RemapClamped
---

|Argument|Description|
|---|---|
|a|from minimum|
|b|from maximum|
|c|to minimum|
|d|to maximum|
|x|value|


Smoothstep
---

|Argument|Description|
|---|---|
|a|minimum|
|b|maximum|
|x|value|


Random
---

|Argument|Description|
|---|---|
|min|minimum|
|max|maximum|

Return a random number between minimum (inclusive) and maximum (inclusive).


RandomInteger
---

|Argument|Description|
|---|---|
|min|minimum|
|max|maximum|

Return a random integer between minimum (inclusive) and maximum (exclusive).


Get
---

|Argument|Description|
|---|---|
|id|block identifier|
|i|index|


GetShifted
---

|Argument|Description|
|---|---|
|id|block identifier|
|i|index|
|d|offset|

Same as **Get(id, i + d)**


Set
---

|Argument|Description|
|---|---|
|id|block identifier|
|i|index|
|value|value|


SetShifted
---

|Argument|Description|
|---|---|
|id|block identifier|
|i|index|
|d|offset|
|value|value|

Same as **Set(id, i + d, value)**


Draw
---

|Argument|Description|
|---|---|
|id|sprite identifier|
|x1|x1|
|y1|y1|
|x2|x2|
|y2|y2|
|x3|x3|
|y3|y3|
|x4|x4|
|y4|y4|
|z|z|
|a|alpha|


DrawCurvedL
---

|Argument|Description|
|---|---|
|id|sprite identifier|
|x1|x1|
|y1|y1|
|x2|x2|
|y2|y2|
|x3|x3|
|y3|y3|
|x4|x4|
|y4|y4|
|z|z|
|a|alpha|
|n|number of segments|
|cxL|cxL|
|cyL|cyL|


DrawCurvedR
---

|Argument|Description|
|---|---|
|id|sprite identifier|
|x1|x1|
|y1|y1|
|x2|x2|
|y2|y2|
|x3|x3|
|y3|y3|
|x4|x4|
|y4|y4|
|z|z|
|a|alpha|
|n|number of segments|
|cxR|cxR|
|cyR|cyR|


DrawCurvedLR
---

|Argument|Description|
|---|---|
|id|sprite identifier|
|x1|x1|
|y1|y1|
|x2|x2|
|y2|y2|
|x3|x3|
|y3|y3|
|x4|x4|
|y4|y4|
|z|z|
|a|alpha|
|n|number of segments|
|cxL|cxL|
|cyL|cyL|
|cxR|cxR|
|cyR|cyR|


DrawCurvedB
---

|Argument|Description|
|---|---|
|id|sprite identifier|
|x1|x1|
|y1|y1|
|x2|x2|
|y2|y2|
|x3|x3|
|y3|y3|
|x4|x4|
|y4|y4|
|z|z|
|a|alpha|
|n|number of segments|
|cxB|cxB|
|cyB|cyB|


DrawCurvedT
---

|Argument|Description|
|---|---|
|id|sprite identifier|
|x1|x1|
|y1|y1|
|x2|x2|
|y2|y2|
|x3|x3|
|y3|y3|
|x4|x4|
|y4|y4|
|z|z|
|a|alpha|
|n|number of segments|
|cxT|cxT|
|cyT|cyT|


DrawCurvedBT
---

|Argument|Description|
|---|---|
|id|sprite identifier|
|x1|x1|
|y1|y1|
|x2|x2|
|y2|y2|
|x3|x3|
|y3|y3|
|x4|x4|
|y4|y4|
|z|z|
|a|alpha|
|n|number of segments|
|cxB|cxB|
|cyB|cyB|
|cxT|cxT|
|cyT|cyT|


Play
---

Play an effect clip with low latency.\
See https://github.com/NonSpicyBurrito/sonolus-wiki/wiki/Audio for more information.

|Argument|Description|
|---|---|
|id|clip identifier|
|dist|minimum time distance from last play of this clip|


PlayScheduled
---

Play an effect clip precisely at a scheduled time in the future.\
See https://github.com/NonSpicyBurrito/sonolus-wiki/wiki/Audio for more information.

|Argument|Description|
|---|---|
|id|clip identifier|
|t|time|
|dist|minimum time distance from last play of this clip|


Spawn
---

Spawn a script with data injected into Entity Memory block at index 0.

|Argument|Description|
|---|---|
|id|script identifier|
|data...|data to inject|


SpawnParticleEffect
---

|Argument|Description|
|---|---|
|id|particle effect identifier|
|x1|x1|
|y1|y1|
|x2|x2|
|y2|y2|
|x3|x3|
|y3|y3|
|x4|x4|
|y4|y4|
|t|duration|
|loop|whether to loop the particle effect or not|

Return a unique identifier of the spawned particle effect, which can be used to move and destroy it.


MoveParticleEffect
---

|Argument|Description|
|---|---|
|id|spawned particle effect identifier|
|x1|x1|
|y1|y1|
|x2|x2|
|y2|y2|
|x3|x3|
|y3|y3|
|x4|x4|
|y4|y4|


DestroyParticleEffect
---

|Argument|Description|
|---|---|
|id|spawned particle effect identifier|


HasSkinSprite
---

|Argument|Description|
|---|---|
|id|sprite identifier|

Return 1 if sprite is available, 0 if not.


HasEffectClip
---

|Argument|Description|
|---|---|
|id|clip identifier|

Return 1 if clip is available, 0 if not.


HasParticleEffect
---

|Argument|Description|
|---|---|
|id|effect identifier|

Return 1 if effect is available, 0 if not.


Judge
---

|Argument|Description|
|---|---|
|src|source position|
|dst|destination position|
|min1|minimum Perfect distance|
|max1|maximum Perfect distance|
|min2|minimum Great distance|
|max2|maximum Great distance|
|min3|minimum Good distance|
|max3|maximum Good distance|

Return 1 if Perfect, 2 if Great, 3 if Good, 0 otherwise.


JudgeSimple
---

For symmetric window cases.

|Argument|Description|
|---|---|
|src|source position|
|dst|destination position|
|max1|maximum Perfect distance|
|max2|maximum Great distance|
|max3|maximum Good distance|

Return 1 if Perfect, 2 if Great, 3 if Good, 0 otherwise.



Easing Functions
---

Support In/Out/InOut/OutIn of Sine, Quad, Cubic, Quart, Quint, Expo, Circ, Back, and Elastic.\
Example: **EaseInQuad**

See https://easings.net/ for more information.

|Argument|Description|
|---|---|
|x|x|


IsDebug
---

Check if debug mode is enabled.

|Argument|Description|
|---|---|

Return 1 if true, 0 if false.


DebugPause
---

Trigger a pause.

|Argument|Description|
|---|---|


DebugLog
---

Log a value.

|Argument|Description|
|---|---|
|value|value to log|