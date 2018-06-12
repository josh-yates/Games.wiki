# Overview
The physics engine handles the motion of objects through the game world. This motion is dictated by external forces, such as gravity, air resistance and electric/magnetic fields. The graphics engine is used to draw the game world, including the background and all the moving objects. In the main program, the physics engine is called first to update the object positions, then the graphics engine draws those updates. Both engines use the _Windows_ coordinate system, which has the origin in the top left corner of the client area (excludes the window border/title bar), the _x_ axis pointing to the right and the _y_ axis pointing downwards.

***
## Physics Engine
The physics engine contains a 2D vector class that is used for velocity and acceleration.
***
## Graphics Engine 
***
## Current Capability
An example of the engine in use is shown below. The ball bounces around the window under the influence of gravity. The collisions with the walls are considered to be elastic.

![](https://raw.githubusercontent.com/josh-yates/Games/master/GraphicsEngine2D/Ball%20bounce%20test.PNG)