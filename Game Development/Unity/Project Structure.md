- Unity project structure revolves around the **Assets** folder as the root for all user-created content, including scripts, prefabs, models, textures, scenes, and materials.
- Generated folders like **Library**, **Temp**, and **obj** are managed by Unity and ignored in version control.
# Folder Organization
Unity project folders are contained within the Assets folder of the project root directory. These folders include:
- **Fonts:** Stores font asset files (`.ttf`, `.otf`) imported for use in UI Text, `TextMeshPro`, or particle systems; Unity generates a Font Texture asset upon import for rendering.
- **[[Prefabs]]:** Contains prefab assets (`.prefab`), which are reusable templates of `GameObjects` with Components, hierarchies, and property overrides for instantiation in scenes.
- **Scenes:** Holds scene files (.unity), representing levels or environments with `GameObjects`, lighting, physics, and navigation data saved as serialized YAML.
- **Scripts:** Houses C# script files (`.cs`) for `MonoBehaviours`, `ScriptableObjects`, or custom Editors; these compile into assemblies for attaching to `GameObjects` or runtime use.
- **Settings:** Typically includes project configuration assets like Input Settings, Physics Materials, Tag Manager, Layer Settings, or custom `ScriptableObject` configs for game parameters.
- **Sounds:** Organizes audio assets (.wav, .mp3, `.ogg`) imported as `AudioClips` for sound effects, music, or voice; supports 2D/3D spatialization via `AudioSource` components.
- **`TextMeshPro`:** Dedicated to `TextMeshPro` assets including fonts (`.asset`), materials, shaders, and sprite atlases for high-quality, dynamic text rendering with effects like outlines or gradients.
- **Textures:** Stores image files (`.png`, `.jpg`, `.tga`) imported as `Texture2D`, Sprite, or `Cubemap` assets for materials, UI, sprites, or skyboxes; import settings control compression, mipmaps, and types.
# Best Practices
## Folder Organization
- For small projects, you can create direct subfolders under project root (e.g., `Scripts/`, `Prefabs/`, `Audio/`).
- For larger projects, group the assets by `feature/context`. For example, `_ProjectName/Player/Prefabs`, `_ProjectName/Weapons/Scripts`, `_ProjectName/UI/Materials`.
## Scene Hierarchy
- In the Scene view Hierarchy, group [[Game Objects]] logically with empty parent objects as dividers (e.g., "UI", "Environment", "Player").
- Avoid unnecessary parent-child relationships to prevent performance hits from traversal loops.
- Use prefab variants for reusability and maintain flat structures where possible.
## Version Control Tips
- Exclude `Library/`, `Logs/`, and `UserSettings/` via `.gitignore` and commit only `Assets/` and `ProjectSettiongs/`.
- Use Unity's version control integration or tools like Git or Plastic SCM for binary-heavy assets.
