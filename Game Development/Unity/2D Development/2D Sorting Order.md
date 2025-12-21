- Since the 2d camera uses the orthographic mode to render objects, the objects are rendered in layers.
- Multiple layers can be added using additional settings in the Sprite's inspector window.
- We can also adjust the order of the sorting layers in layers tab which are sorted from top to bottom.
- The top layer in the layers tab will be in the back and the bottom layers will be on the front.
- Additionally, we can also define the order of sprites on the same layer (using Order In Layer property), lower order will be in the back while higher order will be in the front.

**Adding a custom sorting layer**
To add a sorting layer, select the sprite to view it in the inspector window.
In the [[Sprite Shape Renderer]] component -> Additional Settings -> Sorting Layer -> Add Sorting Layer.
# Overview
- Unity sorts Renderers according to a priority order that depends on their types and usages.
- You can specify the render order of Renderers through their Render Queue.
- In general, there are 2 main render queues: the Opaque queue and the Transparent queue.
- 2D Renderers are mainly within the Transparent queue, and include the [[Sprite Renderer]], [[Tilemap Renderer]], and [[Sprite Shape Renderer]] types.
# Transparent Queue Sorting Order By Priority
2D Renderers within the Transparent Queue generally follow the priority order below:
1. Sorting Layer and Order In Layer
2. Specify Render Queue
3. Distance To Camera (Perspective, Orthographic, Custom Axis sort mode, Sprite Sort Point)
4. Sorting Group
5. Material / Shader
6. `Tiebraker`
## Sorting Layer And Order In Layer
- The Sorting Layer and Order In Layer are available to all 2D Renderers through the Inspector window in the Renderer's properties or via the Unity Scripting API.
- Set the Renderer to an existing sorting layer or create a new one to determine its priority in the rendering queue.
- Change the value of the Order in Layer to set the Renderer's priority among other Renderers within the same sorting layer.
## Specify Render Queue
- You can specify the Render Queue type of the Renderer in its Material settings or in the Shader settings of its Materials.
- This is useful for grouping and sorting Renderers which are using different Materials.
## Distance To Camera
- The [[Camera Component]] sorts the Renderer based on its projection settings.
- The 2 option provided are Perspective and Orthographic.

**Perspective**
In this mode, the sorting distance of a Renderer is the direct distance of the Renderer from the Camera's position.

**Orthographic**
- The sorting distance of a Renderer is the distance between the position of the Renderer and the Camera along the Camera's view direction.
- For the default 2D setting, this is along the (0, 0, 1) axis.

> More details on 2D sorting order can be found [here](https://docs.unity3d.com/6000.2/Documentation/Manual/2d-renderer-sorting.html).

