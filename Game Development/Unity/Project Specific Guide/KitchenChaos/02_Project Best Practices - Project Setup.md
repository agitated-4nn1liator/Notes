# Project Settings

Edit -> Project Settings
Verified the following:
- Graphics -> `URP-HighFidelity` (URP Asset) is selected.
- Graphics -> URP global settings -> `UniversalRenderPipelineGlobalSettings` is selected.
- Quality -> deleted balanced and performant levels

In Assets -> Settings, removed the 2 performant and balanced assets.
In later stages, if we require the other renderers, we can add them by clicking the plus icon in the Project window and selecting Rendering -> URP asset with universal renderer.

# Installing Package For Code Editor

Window -> Package Manager
Selected Packages: Registry and updated the Visual studio editor package.

**Setting up Visual Studio as the default code editor for Unity**
Edit -> Preferences -> External Tools -> Select Visual Studio

# Post Processing

Hierarchy window -> [[Global Volume]] -> Volume component -> Volume profile
Selecting the profile highlights the profile in the project window.
The profile is usually in the Assets > Scenes > `YourScene`
- Delete the existing profile.
- Navigate to volume profile once more and click on new profile.
- Now we can add overrides to this volume profile.

> [!Note]
> All the overrides are added to the selected global volume profile. Changing the profiles, changes the global volume settings.
> So, if you ant to experiment with different lighting effects, use different global volume profiles to easily swap the filters. Use clone option in the Global volume's volume property to clone the profiles.

**Adding Overrides**
Hierarchy -> global volume -> add override -> post-processing

**Troubleshooting Post-Processing effects**
- To see the effects in real time, make sure you are in the game view. Scene view does not show all the post-processing effects.
- If the game view does not show the effects, make sure post processing is enabled on the main camera game object (inspector window).
- Also, Project window -> settings -> make sure URP-High Fidelity is using the a URP-High Fidelity renderer and on the URP High Fidelity renderer, make sure the post-processing is enabled. If the post-processing on the URP High Fidelity Renderer asset is enabled but the data file is not showing anything, disable and enable the post-processing.
- When we are using bloom override, make sure that HDR is enabled in Project window -> Settings -> URP High Fidelity -> Quality -> HDR.

# Camera Alignment

Scene camera and game camera are two different cameras.
To set up the game camera such that it aligns with the scene camera, we can:
Select Main camera object -> `GameObject` -> Align with view
Alternatively, we can use the shortcut: `CTRL + SHIFT + F` once the main camera is selected.

**Camera Position**
For this project, the camera is positioned at:
```text
Position: 0, 21.5, -21.3
Rotation: 46, 0, 0
Scale:    1, 1, 1

Projection:
Field of view: 20
```

# Anti-Aliasing

Anti-aliasing is a graphics rendering technique that smooths out jagged, pixelated edges, along diagonal lines and curves on a digital screen.

It works by blending the colors of edge pixels with the background, tricking the eye into seeing a smooth line instead of a staircase shape.
Unity provides 2 options to change the anti-aliasing settings:

**Main Camera Game Object**
In main camera inspector window, we can select the options provided in the Anti-aliasing property of Camera component in the Rendering category.

**URP High Fidelity Asset**
Project window -> Settings -> URP High Fidelity
Use the Anti-aliasing MSAA options to adjust the anti-aliasing settings.

## Common types of Anti-aliasing in Unity

### MSAA (Multi-sample anti-aliasing)

Samples the edges of geometry multiple times inside the pixel before drawing it. It provides clean, sharp lines with high quality, but it demands a lot of GPU performance.

### FXAA (Fast Approximate Anti-Aliasing)

A post-processing effect that looks at the final flat image and blurs jagged edges. It is very fast and cheap for performance, but it can make the entire screen look slightly soft or blurry.

### TAA (Temporal Anti-Aliasing)

Combines information from past frames and the current frame to smooth edges and reduce motion shimmering. It creates a very film-like, clean image, but it can cause slight "ghosting" or trails behind fast-moving objects.

### SMAA (Subpixel Morphological Anti-Aliasing)

A high-end post-processing technique that searches the image for line patterns and vector-shapes to reconstruct smooth edges. It provides a great balance of sharp details and low performance cost compared to basic FXAA.

# Screen Space Ambient Occlusion

This property can be accessed in URP High Fidelity Renderer asset.

Screen Space Ambient Occlusion (SSAO) is a real-time rendering technique that darkens corners, crevices, and surfaces where objects close to each other block ambient light from entering.

Without SSAO, flat and indirect lighting makes 3D objects look like they are floating or disconnected from their surfaces. SSAO adds subtle, soft contact shadows that ground objects in the environment and give the scene a sense of depth and weight.

# Lighting Window

If the window is not displayed in the editor, it can be accessed using:
Window -> Rendering -> Lighting

This window serves as the primary control center for managing global illumination, environmental settings, and light baking configurations.

