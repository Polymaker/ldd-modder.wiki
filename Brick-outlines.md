![Brick outlines in LDD](images/bo-ldd-preview.png)
# How outlines are defined
The outlines seen on bricks in LDD (when the option is enabled) are actually defined in the mesh files (*.g).

The outlines are defined by a set of six texture maps which applies a square image with a line on each triangle.

Theses six texture maps are actually processed as three pairs for each triangle for a purpose I will explain later.

# How it works
The shader that draws the outlines uses these three images:

![](images/bo-shader-1.png) ![](images/bo-shader-2.png) ![](images/bo-shader-3.png)
*The actual images are only 4x4 pixel and upside-down (they are flipped when rendering)

These images are mapped onto a triangle according to the three pairs of 2D coordinates defined in the outline data of the mesh.

An outline will be drawn when the amount of blue and/or red is above a certain threshold.

Why is there three images you ask? The answer is that they are used to control how the two lines of a pair will be combined.

They can combined either by "union" or "intersection". I will explain later why it is needed.

### How the shader processes outline data:

The shader starts off by finding out which triangle is being drawn and fetches the outline data of this triangle.

It then process each pair of 2D coordinates like this:
1. Get the color of image 1 with the first coordinate
2. Choose between image 2 and 3 according to the sign of the value of X of the second coordinate
3. Get the color of selected image (2 or 3) with the second coordinate

After that, some stuff is done to the obtained colors to obtain an "outline threshold" value. My brain melts each time I try to follow through the code.

### TL;DR
The only thing that is important to remember is that the **second pair** is used to determine if the two coordinates of a pair should be combined by union or intersection. 

A **negative value of X** in the **second pair** will make an **union**.

A **positive value of X** in the **second pair** will make an **intersection**.

# How the outlines are rendered
To make things simple, think of the outlines as an **infinite thin line** that splits a triangle in two: the **upper half is drawn as normal** and the **bottom half is drawn as an outline**.

![](images/bo-mapping-1.png)