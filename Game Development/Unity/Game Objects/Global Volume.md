- Global Volume is a type of volume in the Universal Render Pipeline (URP) that affects the entire scene uniformly.
- It is used to apply effects such as lighting, [[Post Processing]] and environmental settings globally, regardless of the camera's location.
- It is a game object which has 2 components attached to it - [[Transform]] and [[Volume]].

**What is Global Volume**
- The global volume has its volume component set to "global" mode, meaning its effects are applied to everywhere in the scene.
- This contrasts with Local Volume which affects only spatial areas defined by colliders.
- The global volume carries post-processing profiles that define visual effects such as color adjustments, bloom, vignette and more.

**Adding a Global Volume to the Scene**
Right click in the Hierarchy window -> Volume -> Global Volume -> Adjust the settings.

> To see the effects on the scene, make sure that [[Post Processing]] is enabled on the main camera.

> [!Important]
> For troubleshooting the Post-processing issues, see details in the post-processing section of [[02_Project Best Practices - Project Setup]]

# What is a Global Volume?

A **Global Volume** is a `GameObject` that applies **post-processing and environmental visual effects to the entire camera view**.

Think of it as a set of instructions saying:

> "After the scene has been rendered, change the final image in these ways."

For example, you can use it for:

- **`Tonemapping`** - compresses high-dynamic range (HDR) color and brightness values into a limited range that a normal monitor can display.
- **Color grading** - alters the color and luminance of the final image by adjusting contrast, saturation, shadows, `midtones`, and highlights.
- **Bloom** - makes bright light sources bleed or "glow" into surrounding darker areas, simulating how a real-world camera lens handles intense light. It is essential for making neon signs, lasers, glowing magical effects, or the sun look genuinely bright rather than just flatly white.
- **Depth of field** - blurs objects in the foreground or background that are not within the camera's focus distance.
- **Vignette** - This gradually darkens and desaturates the edges of the screen toward the center.
- **Motion blur** - This blurs the image along the direction of fast movement.
- **Exposure** - This controls how bright or dim a scene is.
- **Fog** - This is an environmental effect that progressively obscures objects the further they get from the camera, filling the distance with a solid color or sky texture.
- **Film grain** - This overlays a moving, gritty texture across the screen, mimicking the organic chemical noise found in traditional analog photographic film.
- **Chromatic aberration** - mimics a real-world lens defect where the lens fails to focus all colors to the same convergence point. It creates a distinct color-fringing effect (usually separating into red, green, and blue streaks) along high-contrast edges. It is highly effective for simulating camera damage, drug/sci-fi hallucinations, or explosions.

A simple example:

```
3D Scene
   ↓
Objects are rendered
   ↓
Lighting + Materials + Shaders
   ↓
Camera image
   ↓
GLOBAL VOLUME
   ↓
Post-processing effects
   ↓
Final image on screen
```

So there's an important distinction:

**[[Shaders]]:** primarily determines how something is rendered.

**Volume:** can modify the rendered image/environment based on configured effects.

# Why is it called a "Volume"?

The word **Volume** refers to a region of 3D space.

A Volume can be:

## Global

It affects the entire scene/camera.

```
┌─────────────────────────────┐
│                             │
│        Entire World         │
│                             │
│     🧍       🌳       🏠    │
│                             │
└─────────────────────────────┘
         Global Volume
```

## Local

It affects only a specific region.

For example, imagine entering a mysterious cave:

```
Outside
        ↓
┌───────────────────┐
│      CAVE         │
│                   │
│   Local Volume    │
│                   │
└───────────────────┘
        ↓
     Outside
```

Inside the cave, you could make the scene:

- darker
- more foggy
- colder in color
- more saturated
- affected by a different exposure

When the player leaves the volume, the effect can disappear or blend back into the previous environment.

# How do you create one?

In a URP project, you can generally create:

**`GameObject` → Volume → Global Volume**

You'll get something similar to:

```
Global Volume
│
├── Transform
└── Volume
```

The important component is the **Volume** component.

You'll typically create or assign a **Volume Profile**.

Think of the profile as a collection of visual settings:

```
Volume Profile
│
├── Bloom
├── Color Adjustments
├── Vignette
├── Tonemapping
└── ...
```

# Volume Profile
This is an important distinction.

The **Volume** determines things like:

> "Where does this configuration apply?"

The **Volume Profile** determines:

> "What visual effects and settings should be applied?"

Conceptually:

```
Global Volume
      │
      ▼
Volume Profile
      │
      ├── Bloom
      ├── Color Adjustments
      ├── Vignette
      └── Tonemapping
```

You can think of the profile as a **preset/configuration asset**.

# Example: making a neon scene

Suppose you're making a cyberpunk game.

You have a neon sign that says "Blue".

Your materials and shaders can make the sign emit bright blue light.

Then you could add **Bloom** to your Global Volume.

Bloom makes very bright parts of the image appear to glow outward.

So the shader/material can produce the **bright pixels**, while Bloom creates the additional visual effect around those pixels.

# Global Volume vs Lighting

Another important distinction:

A Global Volume doesn't replace your lights.

For example:

```
Directional Light
      ↓
Illuminates objects

Materials + Shaders
      ↓
Determine surface appearance

Global Volume
      ↓
Modifies the final image / rendering environment
```

You could have a scene with no Global Volume and still have perfectly functional lighting.

Likewise, adding Bloom doesn't actually make a light source physically illuminate nearby objects.

That's why we shouldn't think of Bloom as:

> "Making the object emit light."

It's more accurate to think:

> "Making bright parts of the rendered image visually bleed into surrounding pixels."

# A particularly useful Volume: Color Adjustments

Try adding **Color Adjustments** to a Global Volume.

You'll encounter properties such as:

- Post Exposure
- Contrast
- Color Filter
- Hue Shift
- Saturation

Imagine you have a normal scene:
You could shift the color grading toward blue:
Or increase saturation for a more vibrant visual style.

This is commonly used to establish the **mood** of a game.

For example:

**Horror**
- Lower exposure
- Desaturated colors
- Cool color grading
- Vignette

**Dreamlike**
- Higher saturation
- Bloom
- Soft exposure
- Warm color grading

The underlying game hasn't changed. The **presentation of the rendered image** has.

# Global Volume vs Local Volume

This distinction is worth remembering.

## Global Volume

```
Effect applies everywhere
```

Useful for:

- Overall color grading
- Global tone mapping
- General visual style
- Effects that should always be active

## Local Volume

```
Effect applies within a region
```

Useful for:

- Entering a cave
- Underwater areas
- Poison clouds
- Dream sequences
- Different areas having different visual moods

And you can have multiple volumes with different **priorities** and blending behavior.

