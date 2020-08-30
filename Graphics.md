Graphics
===

Graphics related topics.


Screen Coordinate
---

Sonolus uses a cardinal coordinate system with (0, 0) at center of the screen with 1 unit equals to half of screen height, and positive direction goes top/right of the screen.\
This means y = -1 to y = 1 covers the whole screen height, and x = -aspectRatio to x = aspectRatio covers the whole screen width.\
You can obtain screen aspect ratio from Level Data block.


Z Value
---
When using **Draw**, z value is used to order rendering order of quads.\
Z value of a quad must be between 0 and 1000 in order for it to be rendered.


Quad
---

Quad (quadrilateral) is the basic shape used in rendering.\
Four points in the order of lower left, upper left, upper right, lower right, are used to define a quad.

When texturing background quad, perspective interpolation is used to create 3D depth perception.\
When texturing quad by **Draw** function, bilinear interpolation is used to preserve 2D proportions.


Curved Sprite
---

**DrawCurvedL**, **DrawCurvedR**, **DrawCurvedLR**, **DrawCurvedB**, **DrawCurvedT**, and **DrawCurvedBT** are used for drawing a quad with one or two edges curved.\
Edges are curved using 3 points as control points for a quadratic bezier curve, quad then is rendered as multiple continuous segments.

Higher the segment count, smoother the edge will be while also more expensive to compute and draw.\
It is recommended to use the lowest segment count possible to improve performance.\
Level Data block provides user's current graphics quality settings, and segment count can be adjusted according to it to further improve performance on low end devices.