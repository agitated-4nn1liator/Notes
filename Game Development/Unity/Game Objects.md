- All objects in the game are `GameObject`.
- However, `GameObject` can't do anything on it's own. We need to add components to the object to distinguish them and give them features relevant to their behavior.

> `GameObject` acts as a container for [[Components]], which implement the functionality.

**For example:**
A solid cube object has a Mesh Filter and Mesh Renderer components, to draw the surface of the cube, and a Box Collider component to represent the volume of the cube in terms of physics.

- A `GameObject` always has a Transform component attached to it to represent its position and orientation.
- Other components can be added from the Editor's component menu (Inspector) or from a custom script.