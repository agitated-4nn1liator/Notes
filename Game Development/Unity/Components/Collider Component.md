---

---
#ScriptingAPI 
Collider components are used to detect collisions and triggers in both 2D and 3D physics simulations.

**Common Properties of 3D Colliders provided by Unity:**

| **Property**          | **Description**                                                                                                                                                                                                                                                                                  |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Edit Collider**     | Enable this option to display the collider's contact points in the Scene view. The control points can be used to modify the shape of the collider.                                                                                                                                               |
| **Is Trigger**        | Enable this option to use the Collider as a trigger for events. When enabled, other colliders pass through this collider (this collider is ignored by the Physics engine) and trigger the messages `OnTriggerEnter`, `OnTriggerStay`, and `OnTriggerExit`.                                       |
| **Provides Contacts** | Enable this option to generate contact information at all times. Usually , a collider only generates contact data if there is something to send it to; in this case `OnCollisionEnter`, `OnCollisionStay`, or `OnCollisionExit`. This option is disabled by default as it is resource-intensive. |
| **Material**          | It contains a reference to the [[Physics Material]] that determines how the collider interacts with other.                                                                                                                                                                                       |

**Common Properties of 2D Colliders provided by Unity:**

| **Property**    | **Description**                                                                                                                                                                                                                            |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Material**    | Select the Physics Material 2D that determines properties of collisions, such as friction and bounciness.                                                                                                                                  |
| **Is Trigger**  | Enable this if you want the collider to behave as a trigger. The physics system will ignore this collider when the option is enabled.                                                                                                      |
| **Auto Tiling** | Enable this if the [[Sprite Renderer]] component for the selected Sprite hast the Draw Mode set to Tiled. This automatically updates the shape of the collider, allowing it to automatically readjust when the Sprite's dimensions change. |
| **Offset**      | Sets the local offset values of the Collider 2D geometry.                                                                                                                                                                                  |
| **Size**        | Sets the size of the box in local space units.                                                                                                                                                                                             |
| **Edge Radius** | It forms a radius around the edge of the collider. This results in a larger Collider 2D with rounded convex corners. The default value is 0 (no radius).                                                                                   |
# 3D Colliders
## Box Collider
- The Box Collider component is a built-in box-shaped collider for 3D Game Objects.
- It is useful for in-application items such as boxes and crates, or as a simple collider shape that you can stretch and flatten to make ledges, steps, and any other cuboid objects.

> The scripting API documentation for Box Collider can be found [here](https://docs.unity3d.com/ScriptReference/BoxCollider.html).
## Sphere Collider
- It is a built-in sphere shaped collider.
- It is useful for in-application items such as balls and marbles, or as a simple collider shape that you can stretch and scale to make marbles, projectiles, planets, and other spherical objects. 
- Sphere colliders are also useful for items that need to roll and tumble, such as falling boulders.

> The Scripting API documentation for the Sphere Collider can be found [here](https://docs.unity3d.com/ScriptReference/SphereCollider.html).
## Mesh Collider
- The Mesh Collider component takes a [[Mesh Asset]] and builds a collider that matches the geometry of that mesh.
- Mesh Colliders are a convenient way to represent complex shapes and can provide more accurate collision detection for complex geometry than primitives.
- However, for moving or dynamic objects, primitive colliders can be more efficient because they offer more stability and better-performing physics simulation.
- Mesh Colliders that are marked as Convex can collide with other Mesh Colliders.

| **Property**                 | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Convex**                   | This makes the Mesh Collider collide with other Mesh Colliders. Convex Mesh Colliders are limited to 255 triangles.                                                                                                                                                                                                                                                                                                                                                                           |
| **Cooking Options**          | This affects how the physics system processes meshes. When the Cooking Option is set to any other value than None (default), the Mesh Collider must use a Mesh that has an `isReadable` value of `true`. (See [Prepare a mesh for Mesh Colliders](https://docs.unity3d.com/6000.3/Documentation/Manual/prepare-mesh-for-mesh-collider.html))                                                                                                                                                  |
| *None*                       | Disabled by default. Disables all cooking options.                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| *Everything*                 | Enabled by default. Enables all cooking options.                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| *Cook for Faster Simulation* | The cooking process preprocesses the mesh data and stores it in memory to speed up runtime calculations. This is useful for complex meshes in the scene. When this setting is disabled, the physics system uses a faster cooking time, but retrieves the mesh data more slowly at runtime. This is enabled by default.                                                                                                                                                                        |
| *Enable Mesh Cleaning*       | The cooking process attempts to clear the mesh of degenerate triangles on the mesh (that is, triangles in which all three points are collinear, and do not form a triangle shape) and other geometrical artifacts. This results in a mesh that is better suited for use in collision detection, and tends to produce more accurate contact points. When this setting is disabled, the physics system uses a faster cooking time but implements less optimization. This is enabled by default. |
| *Weld Colocated Vertices*    | The cooking process combines vertices that have the same position. This results in a mesh that is better suited for use in collision detection, and tends to produce more accurate contact points. When this setting is disabled, the physics system uses a faster cooking time but implements less optimization. This is enabled by default.                                                                                                                                                 |
| *Use Fast Midphase*          | The cooking process uses the fastest mid-phase acceleration structure and algorithm available for your output platform. The fastest algorithm doesn’t require any R-Trees for spatial access. If you encounter midphase issues at runtime, disable this option. Instead, Unity then uses the slower legacy midphase algorithm. This is enabled by default.                                                                                                                                    |
| **Mesh**                     | Reference to the Mesh to use for collisions.                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
> See [Introduction to Mesh Colliders](https://docs.unity3d.com/6000.2/Documentation/Manual/mesh-colliders-introduction.html) for more details on how Mesh Colliders work.
## Terrain Collider
- Terrain Collider matches the shape of the terrain exactly, for extremely accurate Terrain collision detection.
- It is the most accurate type of collider for 3D terrains.

> An introduction to Terrain Collider can be found [here](https://docs.unity3d.com/6000.2/Documentation/Manual/terrain-colliders-introduction.html).

- The Terrain Collider builds a collider that matches the geometry of the [[Terrain]] Game Object it is attached to.

**Additional Properties**

| **Property**              | **Description**                                                                                                                                                                                                                                                                         |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Terrain Data**          | Choose the [[TerrainData]] asset. The Terrain Collider builds a collider shape based on the terrain data asset properties.                                                                                                                                                              |
| **Enable Tree Colliders** | Enable this to automatically generate colliders for any [[Trees]] on the terrain. It makes the collider more accurate but is more computationally demanding. It should be used only if the scene requires physics interactions with the trees on the terrain. It is enabled by default. |
> The Scripting API documentation for the Box Collider 2D can be found [here](https://docs.unity3d.com/ScriptReference/TerrainCollider.html).
## Wheel Collider
- It is a collider for ground vehicles.
- It has built-in collision detection, wheel physics, and a slip based tire friction model.

> This [tutorial](https://docs.unity3d.com/6000.3/Documentation/Manual/WheelColliderTutorial.html) guides on how to work with wheel colliders.

| **Property**                 | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Mass**                     | Set the mass of the Wheel Collider (in kgs). The default is 20.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Radius**                   | Set the radius of the wheel (in meters). Use this to adjust the size of the wheel collider. The default value is 0.5.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Wheel Damping Rate**       | Set the rate at which the wheel’s rotational movement slows down when no forces are present (for example, when there is no acceleration). Higher values apply more damping, and cause the wheel to slow down more quickly. Lower values apply less damping, and the wheel takes longer to come to a stop. Use this property to fine-tune the responsiveness of wheels on a simulated vehicle. The default value is 0.25.                                                                                                                                                                                                                               |
| **Suspension Distance**      | Set the maximum distance along the vertical Y axis that the Wheel collider can move from its target position (the position when equal or no forces are present). When the wheel encounters an uneven surface or an obstacle, it can move up or down within this defined range of vertical movement, simulating a suspension system compressing or extending.  The default value is 0.3. A larger value provides more room for the wheel to move, allowing it to handle larger bumps or obstacles. A smaller value restricts the wheel’s travel, making it less capable of dealing with rough terrain or obstacles with significant height differences. |
| **Force App Point Distance** | Set the point on the wheel where Unity should apply wheel forces. The value expresses the point as distance in meters along the vertical Y axis from the base of the wheel at rest. The default value is 0, which places the point at the wheel’s base. For vehicle simulation, the ideal value is one which applies forces slightly below the vehicle’s center of mass.                                                                                                                                                                                                                                                                               |
| **Center**                   | Position the center of the wheel relative to the Game Object's transform. The default value for each axis is 0.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
### Suspension Spring
- The suspension spring properties simulate the behavior of a vehicle's suspension system.
- To do this,, the Wheel Collider sets a target position on the vertical y-axis that it always tries to return to and has Spring and Damper properties that apply forces to return it to that position.

| **Property**        | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Spring**          | Set the stiffness of the simulated spring (in newtons per meter). The default value is 3500 N/m, which simulates a normal vehicle.                                                                                                                                                                                                                                                                                                                                                                                  |
| **Damper**          | Set the strength of the simulated damper or shock absorber (in Newton-seconds per meter squared). The default value is 4500 N-s/m2, which simulates a normal vehicle.                                                                                                                                                                                                                                                                                                                                               |
| **Target Position** | Define the Wheel Collider's rest point (that is, the location of the center of the Wheel collider when there are no forces or equal forces acting upon it) along the Suspension Distance. A value of 0 indicates the point of fully extended suspension (the bottom of the suspension distance). A value of 1 indicates the point of fully compressed suspension (the top of the suspension distance). By default the target position is 0.5. For most vehicle simulations, a typical value is between 0.3 and 0.7. |
### Forward Friction and Sideways Friction
The Forward Friction and Sideways Friction properties correspond to the points in the following wheel curve diagram:
![[Collider_Components_wheel_curve_diagram.png]]
For more details, see [Wheel Collider Friction](https://docs.unity3d.com/6000.3/Documentation/Manual/wheel-colliders-friction.html)

| **Property**        | **Description**                                                                                                                                                                                                               |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Extremum Slip**   | The value of the Extremum point on the Slip axis. The default is 0.4.                                                                                                                                                         |
| **Extremum Value**  | The value of the Extremum point on the Force axis. The default is 1.                                                                                                                                                          |
| **Asymptote Slip**  | The value of the Asymptote point on the Slip axis. The default is 0.8.                                                                                                                                                        |
| **Asymptote Value** | The value of the Asymptote point on the Force axis. The default is 0.5.                                                                                                                                                       |
| **Stiffness**       | The multiplier for the **Extremum Value** and **Asymptote Value** values. The default is 1. The stiffness changes the stiffness factor of the friction. Setting this to zero completely disables all friction from the wheel. |

> The Scripting API documentation for the Box Collider 2D can be found [here](https://docs.unity3d.com/6000.3/Documentation/ScriptReference/WheelCollider.html).
# 2D Colliders
## Box Collider 2D
- Unity has separate versions of Box Collider for 2D and 3D use cases. Box Collider 2D is the 2D version of the Box Collider.
- It defines rectangular collision bounds, ideal for walls, crates, or platforms.

> The Scripting API documentation for the Box Collider 2D can be found [here](https://docs.unity3d.com/ScriptReference/BoxCollider2D.html).
## Circle Collider 2D
- It is a Collider 2D component that interacts with the 2D physics system for collision detection.
- It is circular in shape with a defined position and radius within the local coordinate space of a sprite.
- The properties of the Circle Collider 2D is the same as Box Collider 2D.

> The Scripting API documentation for the Circle Collider 2D can be found [here](https://docs.unity3d.com/ScriptReference/CircleCollider2D.html).
## Polygon Collider 2D
- This 2D collider component's shape is a freeform edge of line segments that you can adjust to fit the shape of a sprite, or any other shape.
- The edge must completely enclose an area for the collider to work.

**Additional Properties:**

| **Property**             | **Description**                                                                                                                                                                                                  |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Composite Operations** | Select the composite operation used by an attached Composite Collider 2D component. Selecting any value other than none will result in tother properties being controlled by the attached Composite Collider 2D. |
| *None*                   | Select this to have no composite operation take place.                                                                                                                                                           |
| *Merge*                  | Select this to have this composite operation compose geometry using a Boolean OR operation.                                                                                                                      |
| *Intersect*              | Select this to have this composite operation compose geometry using a Boolean AND operation.                                                                                                                     |
| *Difference*             | Select this to have this composite operation compose geometry using a Boolean NOT operation.                                                                                                                     |
| *Flip*                   | Select this to have this composite operation compose geometry using a Boolean XOR operation.                                                                                                                     |
> The Scripting API documentation for the Polygon Collider 2D can be found [here](https://docs.unity3d.com/6000.3/Documentation/ScriptReference/PolygonCollider2D.html).
## Edge Collider 2D
- The Edge Collider's shape is an edge made of line segments that can be modified to fit the shape of a sprite.
- The collider's end-points don't need to meet to function, unlike Polygon Collider 2D.

**Additional Properties**

| **Property**                 | **Description**                                                                                                                                                                      |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Use Adjacent Start Point** | Enable this property to calculate the collision response using the **Adjacent Start Point** to form the collision normal when a collision occurs at the Edge Collider’s start point. |
| **Adjacent Start Point X/Y** | Set the adjacent x and y-coordinates of the Adjacent Start Point.                                                                                                                    |
| **Use Adjacent End Point**   | Enable this property to calculate the collision response using the **Adjacent End Point** to form the collision normal when a collision occurs at the Edge Collider’s end point.     |
| **Adjacent End Point X/Y**   | Set the x and y-coordinates of the Adjacent End Point.                                                                                                                               |
> The Scripting API documentation for the Polygon Collider 2D can be found [here](https://docs.unity3d.com/ScriptReference/EdgeCollider2D.html)..
## Composite Collider 2D
- Composite Collider 2D is a collider component that, unlike other colliders, does not define an inherent shape.
- It merges the shapes of any Box Collider 2D or Polygon Collider 2D.
- The Composite Collider 2D uses the vertices from any of these Colliders and merges them together into new geometry controlled by the Composite Collider 2D itself.
- The Box Collider 2D and the Polygon Collider 2D have a **Used By Composite** checkbox which needs to be enabled to attach them to the Composite Collider 2D.
- These Colliders also need to be attached to the same [[Rigidbody]] as the Composite Collider 2D.

| **Property**        | **Description**                                                                                                                                                                                                                                                                                       |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Density**         | Changes the mass calculations of the [[Game Objects]] associated Rigidbody 2D. If the density is set to 0, its associated Rigidbody 2D ignores the Collider 2D for all mass calculations. This option is only available if the **Use auto mass** is enabled on the associated Rigidbody 2D component. |
| **Geometry Type**   | When merging Colliders, the vertices from the selected Colliders are composed into one of two different geometry types. Use this drop-down to set the geometry type to either **Outlines** or **Polygons**.                                                                                           |
| *Outlines*          | Produces a Collider 2D with hollow outlines, identical to what Edge Collider 2D produces.                                                                                                                                                                                                             |
| *Polygons*          | Produces a Collider 2D with solid polygons, identical to what Polygon Collider 2D produces.                                                                                                                                                                                                           |
| **Generation Type** | The method used to control when geometry is generated when either the Composite Collider 2D is changed, or any of the Colliders it is composing is changed.                                                                                                                                           |
| *Synchronous*       | When a change is made to the Composite Collider 2D or any of its associated colliders, Unity generates new geometry immediately.                                                                                                                                                                      |
| *Manual*            | New geometry generation happens only when you request it. To request generation, either call the `CompositeCollider2D.GenerateGeometry` script API, or click the **Regenerate Geometry** button that appears under the selection.                                                                     |
| **Vertex Distance** | Set a value for the minimum spacing allowed for any vertices gathered from Colliders being composed. Any vertex closer than this limit is removed. This allows control over the effective resolution of the vertex compositing.                                                                       |
| **Edge Radius**     | Controls a radius around edges, so that vertices are circular. This results in a larger Collider 2D with rounded convex corners. The default value for this setting is 0 (no radius). This only works when the **Geometry Type** is set to **Outlines**.                                              |
> The Scripting API documentation for the Composite Collider 2D can be found [here](https://docs.unity3d.com/560/Documentation/ScriptReference/CompositeCollider2D.html).
## Custom Collider 2D
- Like other Collider 2D, Custom Collider 2D also interacts with the 2D physics engine.
- However, unlike other colliders, you do not configure the Custom Collider 2D In-Editor, instead the Collider is configured by assigning a [[PhysicsShape2D]] geometry to it via the [[PhysicsShapeGroup2D]] API.
- The Collider can be further modified by adding, removing and modifying the `PhysicsShape2D`.
- Custom Collider 2D can be made to represent any type of shape, or emulate other types of Collider 2D.

**Additional Properties**

| **Property**                        | **Description**                                                             |
| ----------------------------------- | --------------------------------------------------------------------------- |
| **Custom Shape Count** (Read only)  | Indicates how many `PhysicsShape2D` the collider is using.                  |
| **Custom Vertex Count** (Read only) | Indicates how many vertices all `PhysicsShape2D` in the Collider are using. |
**Using the Custom Collider 2D**
- `PhysicsShape2D` can be assigned to the Custom Collider 2Deither during edit mode or play mode.
- When modifying the Custom Collider 2D in Edit mode, Unity saves all assigned `PhyysicsShape2D` and associated vertices in the Unity scene and the `CustomCollider2D` retains the configuration when the scene is loaded.
- This makes it possible to use Edit mode authoring scripts to create custom geometry.
- When modifying the Custom Collider 2D during Play mode, the collider will not retain any changes made to assigned `PhysicsShape2D` and their associated vertices, and all changes will be lost when exiting play mode.

> The Scripting API documentation for the Custom Collider 2D can be found [here](> The Scripting API documentation for the Composite Collider 2D can be found).
## Tilemap Collider 2D
Tilemap Collider 2D component generates collider shapes for [[Tile Asset]] on a [[Tilemap]].

| **Property**              | **Description**                                                                                                                                                                                                                                                                                                                                      |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Max Tile Change Count** | Set the maximum number of tile changes(adding or removing tiles to the tilemap) to accumulate before doing a full collider rebuild instead of an incremental rebuild. A high number of accumulated changes can cause the incremental rebuild of the Tilemap Collider 2D to be slower than a full rebuild. Decrease this value to resolve this issue. |
| **Extrusion Factor**      | Set the amount to extrude the collider shape of each tile (in Unity world space units). This minimizes the gaps between the collider shapes of neighboring tiles and brings them to within the minimum vertex diistance set in the Composite Collider 2D component, which can then compose the tile colliders together.                              |
| **Composite Operations**  | Select the Composite operations (None, Merge, Intersect, Difference, Flip) used by an attached Composite Collider 2D component.                                                                                                                                                                                                                      |
> The Scripting API documentation for the Custom Collider 2D can be found [here](> The Scripting API documentation for the Custom Collider 2D can be found).
