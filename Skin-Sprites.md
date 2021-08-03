Skin Sprites
===

Skin sprites are graphical elements of a skin.


Notes
---

Seven color themed notes should be provided: Neutral (0), Red (1), Green (2), Blue (3), Yellow (4), Purple (5), and Cyan (6).\
Notes should be general purposed and skins should not make assumption about the usage of each note unless the skin is specialized for specific engines.


Resizing
---

If not specified, skin sprites should be rendered with 1:1 aspect ratio.\
If specified, skin sprites then can be stretched in the respective direction when rendering.


Standard Skin Sprites
---

The following skin sprites must be included in a skin:

|id|Resizing|Description|
|---|---|---|
|1000-1006||note head|
|2000-2006||note tick|
|3000-3006||note tail|
|11000-11006|vertical|note connection|
|11100-11106|vertical|note connection seamless|
|12000-12006|horizontal|simultaneous connection|
|12100-12106|horizontal|simultaneous connection seamless|
|21000-21006||directional marker|
|22000-22006||simultaneous marker|
|40000|both|stage middle|
|40001|vertical|stage left border|
|40002|vertical|stage right border|
|40004|horizontal|stage top border|
|40008|horizontal|stage bottom border|
|40005||stage top-left corner|
|40006||stage top-right corner|
|40009||stage bottom-left corner|
|40010||stage bottom-right corner|
|40100|vertical|lane|
|40110|vertical|lane seamless|
|40200|vertical|lane alternative|
|40210|vertical|lane alternative seamless|
|41000|horizontal|judgment line|
|41001||note slot|
|42000|both|stage cover|