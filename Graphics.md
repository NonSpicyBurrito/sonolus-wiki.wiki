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