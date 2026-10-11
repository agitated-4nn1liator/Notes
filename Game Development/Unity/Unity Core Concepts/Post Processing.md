- It is the process of applying full-screen filters and effects to a camera's rendered image buffer after the scene is captured but before it is displayed on the screen.
- These effects enhance visual quality, simulate camera or film properties, and add stylistic improvements like color grading, bloom, vignette, or depth of field.

**Key Features**
- *Effects Variety:* Includes subtle adjustments (e.g., exposure, contrast) to dramatic stylizations (e.g., motion blur, ambient occlusion) for realism or artistic looks.
- *Application Methods:* In URP/HDRP, effects are managed via Volume components on `GameObjects` (global or local); older Built-in pipelines use Post Process Volume and Layer components.
- *Performance Note:* Effects are efficient but can impact frame rates, so they're optimized for real-time use in games.

> To enable post-processing on the camera, make sure the Post Processing option is enabled in the Rendering section of the Camera component of Main Camera `GameObject`.
> After the option is enabled, add a [[Global Volume]] object and assign a Post Processing profile.

