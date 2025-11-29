- Global Light 2D is a `GameObject` that has the [[Light 2D]] component set to global light type.
- It is designed for 2D rendering in the Universal Render Pipeline (URP).
- It applies a uniform lighting across the scene, simulating a directional light like the Sun, affecting all targeted sorting layer with customizable color and intensity.

**Key Properties**
- *Light Type:* Set to Global for scene-wide coverage, unlike Point, Spot or Sprite lights which are localized.
- *Target Sorting Layers:* Controls which layers receive the light; only one Global Light 2D per blend style and sorting layer is allowed.

**Creating a Global Light 2D Game Object**
- Right click in Hierarchy -> Light -> Global Light 2D.
- Ensure URP is installed with 2D renderer asset assigned in project settings and Graphics Settings.
- Upgrade scene materials via Edit -> Rendering -> Upgrade to URP 2D Renderer for compatibility.

