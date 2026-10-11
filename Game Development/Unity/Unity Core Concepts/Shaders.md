A **shader is a program that tells the GPU how to calculate the appearance of something**.

In simple terms:

> A shader tells the computer **how a surface should be drawn**.

For example, a shader can determine whether an object looks:

- metallic
- shiny
- rough
- transparent
- glowing
- reflective
- wet
- frozen
- cartoon-like
- invisible
- distorted
- animated

So when you look at a red, shiny metal object in a game, its appearance isn't simply "stored as red and shiny."

The GPU is running shader code that calculates what its pixels should look like.

# Where does the shader fit into the picture?

The chain to make an object visible on screen look something like this:

```ttext
Mesh Filter
    ↓
   Mesh
    ↓
Mesh Renderer
    ↓
 Material
    ↓
 Shader
    ↓
 Pixels on screen
```

A **Material uses a Shader**.

For example:

```
Mesh
  │
  ▼
Mesh Renderer
  │
  ├── Material
  │      │
  │      └── Shader
  │
  ▼
GPU
  │
  ▼
Screen
```

Think of it like this:

**Mesh**
> "This is my shape."

Material
> "These are the values I want to use."

**Shader**
> "Here's how those values should be turned into pixels."

That's the fundamental relationship.

# Material vs Shader

This distinction confuses almost everyone initially.

Suppose we have two cubes:

```
Cube A ──► Red Material
Cube B ──► Blue Material
```

They could use the **same shader**.

For example:

```
                 Standard/Lit Shader
                  /             \
                 /               \
        Red Material          Blue Material
             ↓                     ↓
          Red Cube              Blue Cube
```

The shader contains the **rules**.

The material contains the **values** supplied to those rules.

This is similar to programming:

```
class Enemy
{
    int health;
    float speed;
}
```

The class defines the structure/rules.

Different enemies can have different values:

```
Enemy A → health = 100
Enemy B → health = 500
```

Likewise:

```
Shader → defines how rendering works
Material → provides particular values
```

# Why do we need shaders?

Because the GPU has to determine the color of potentially **millions of pixels every frame**.

Imagine a 1920 × 1080 game:

```
1920 × 1080 ≈ 2 million pixels
```

And the game might render at 60 FPS.

That's roughly:

```
2,000,000 × 60
≈ 120 million pixel calculations per second
```

And that's just a simplified way of looking at it.

Shaders allow the GPU to perform these calculations **massively in parallel**.

That's why shaders are so powerful.

# The two shader stages you should learn first

You will eventually encounter many types of shaders, but two concepts are fundamental:

## Vertex Shader

Works primarily with **vertices**.

It can determine things such as:
- where vertices appear on screen
- transformations
- deformations

For example, imagine a plane:

```
Before:

───────────────
```

A vertex shader could move its vertices:

```
After:

   /\      /\
__/  \____/  \__
```

This can be used for things like:

- waving flags
- water
- terrain deformation
- character effects
- explosions

## Fragment/Pixel Shader

Works on the fragments/pixels generated during rendering.

It determines things such as:

> "What color should this pixel be?"

For example:

```
Pixel position
      +
Material properties
      +
Textures
      +
Lighting
      +
Other calculations
      ↓
Final pixel color
```

This is where many visual effects happen.

# A very simple example

Imagine a shader that simply says:

> Every pixel should be red.

Conceptually:

```
for every pixel:
    output red
```

You'd get:

```
████████████
████████████
████████████
```

Now imagine the shader says:

> Look at the object's texture and use the texture's color.

Now the result could be:

```
Texture
   ↓
Shader
   ↓
Object appearance
```

Then we can add lighting:

```
Texture
   +
Light direction
   +
Surface direction
   +
Material properties
   ↓
Shader
   ↓
Final appearance
```

That's essentially what modern lit shaders do, although the actual process is considerably more sophisticated.

# What is a texture then?

Another important distinction:

**Texture ≠ Shader**

A texture is basically **image data**.

For example:
![[texture01.jpg]]
![[texture02.jpg]]![[texture03.jpg]]
![[texture04.jpg]]
![[texture05.jpg]]
You might have:

```
brick_albedo.png
brick_normal.png
brick_roughness.png
```

The shader knows how to use these textures.

For example:

```
             Material
                 │
       ┌─────────┼─────────┐
       ↓         ↓         ↓
    Albedo     Normal   Roughness
       │         │         │
       └─────────┼─────────┘
                 ↓
              Shader
                 ↓
              GPU
                 ↓
               Image
```

# What does "lighting" have to do with shaders?

A shader can calculate how light interacts with a surface.

Imagine a sphere:

```
       ☀
        \
         \
       ( ● )
```

The shader can use information such as:

- direction of the light
- direction of the surface
- camera direction
- surface normal
- material properties

to calculate something like:

> "This part of the sphere faces the light, so it should be brighter."

and:

> "This part faces away from the light, so it should be darker."

That's why changing the lighting in a game changes how objects appear.

# What is a "normal"?

A **normal** is a direction perpendicular to a surface.

For example:

```
       ↑ Normal
       │
───────●─────── Surface
```

For a 3D surface, `normals` tell the rendering system:

> "Which direction is this part of the surface facing?"

That's extremely useful for lighting calculations.

For example:

```
Light
  ↓
  ↓
  ↓
──────────
    ↑
  Normal
```

The shader can compare the light direction with the surface normal to determine how strongly that surface should be illuminated.

# Why shaders are so important for game development

Shaders aren't only about making objects "look pretty."

They are used for gameplay feedback too.

For example, imagine an enemy gets hit.

Instead of changing its model, you could use a shader to make it:

```
Normal
  ↓
Red flash
  ↓
Normal
```

Or you could create:

- damage flashes
- outlines
- dissolve effects
- force fields
- holograms
- invisibility
- water
- fire
- portals
- night vision
- heat vision
- minimap effects
- screen distortion
- fog
- toon shading

This is why understanding shaders becomes extremely valuable once you move beyond basic Unity projects.

# Unity's Shader Graph

If you're learning modern Unity, you'll encounter **Shader Graph**.

Instead of immediately writing shader code, you can construct shader logic visually:

```
[Texture]
     │
     ▼
[Multiply] ───► [Color]
     │
     ▼
[Shader Output]
```

This is an excellent way to learn shader concepts because you can see how data flows through the shader.

But there's an important distinction:

> **Shader Graph doesn't eliminate the need to understand shaders.**

It gives you a visual way of constructing them.

Eventually, understanding concepts such as:

- vertices
- fragments
- normals
- UVs
- textures
- lighting
- coordinate spaces
- interpolation
- GPU execution

will make Shader Graph much easier to use effectively.
