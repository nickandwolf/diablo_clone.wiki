Alright, you did it. You made the mistake of clicking on this page. Now you gotta suffer my shit explanation.

# RENDERING
The way we render shit is dumb. We have a Vector filled with all objects we need to render and then sort it using their Y position (lowest first). We then render in that order so tiles cover the correct shit when walking around.

To render we really just need 3 things: the SpriteSheet to render, the Frame to render the specific part we need, and the Position to say where it goes.

Finally to ensure sprites layer properly, we have a Layer variable. 0 is always the lowest (the floor). 1 is stuff that's short (items on the ground). 2 is human sized shit (players, monsters). 3 is ceiling shit (parallax scrolling beams anyone?).

# RENDER OBJECTS
We made a wrapper class called "ParentObject". It holds everything we should need to render stuff and (later) to handle game logic. Currently the only Child Class is Player.

# COLLISION
Collision was working in C but not quiet yet in C++. It works by taking an initial Rectangle and mixing it with the Position to ensure it moves the right way. We then iterate through all RenderObjects to check if there is a collision.

# INPUT
Input doesn't work yet, dummy.