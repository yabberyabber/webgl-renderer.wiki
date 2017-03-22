# Webgl renderer file format

# Team members
Andrew Nelson

Michael Griffith

# abstract
Blender file formats suck.  They are hard to diff and hard for humans to read.  This project is to create a new file format for 3D scenes that can be rendered in openGL easily.  

# Youtube demo
General overview: https://youtu.be/1zvbMkwnWwY

Importing from Opengl obj files: https://www.youtube.com/watch?v=THJvWkMDgTo

# Figures with captions
Teapot loaded into blender
![]( http://i.imgur.com/9V6zHNM.png)

.

.

.

Teapot scene exported into an obj file
![](http://i.imgur.com/MNqQJgb.png)

.

.

.

Using our tool to convert teapot into a json file
![](http://i.imgur.com/mCHPbfn.png)

.

.

.

Incorporating teapot into our scene
![](http://i.imgur.com/9V6zHNM.png)

.

.

.

Teapot in our scene
![](http://i.imgur.com/Ept1jVv.png)

.

.

.

Teapot in our scene
![](http://i.imgur.com/Rywojhh.png)

# Descriptions of methods used
We describe the scene as a whole as a json object.  There is a set of scenes (and subscenes), and a set of shaders.  Shaders are defined in the standard glsl language and stored as strings.  Scenes are defined either as a list of points or a list of smaller scenes with transforms applied to them.  To render, we recurse through the scenes and apply all transforms on the stack in sequence.  

The demo has four shaders included: phong, normal, flat-color, and color-attribute.  The demo also includes a box, a bunny, and a teapot for the user to play around with.  

# Summary
The resulting project is underwhelming.  We put a lot of energy into developer tools (algorithms to render the scene, programs to convert between existing file formats) and didn't put any effort into user-facing tools (allowing the user to move through the scene and allowing the user to edit the scene with a graphical interface).  As a result, the work we put in might be difficult to appreciate.

