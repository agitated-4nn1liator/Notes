- They are pre-fabricated Game Objects (reusable assets) that store a complete `GameObject`, including its components, properties, child hierarchy, and configurations.
- They are useful for easy instantiation across scenes or projects without any reconfiguration.
- They act as blueprints, meaning any changes to the source prefab are automatically propagated to all instances, while instances allow individual overrides highlighted in blue in the Hierarchy.

**Creating Prefabs**
- Drag a configured Game Objects from the Hierarchy to the Project Window (typically `Assets/Prefabs`) to generate a `.prefab` file.
- It is represented by a blue cube icon.

**Creating Prefab Variants**
- To create a prefab variant in Unity, right click on the existing prefab in the project window, select "Create" and then select "Prefab Variant".
- This will generate a new `.prefab` file inheriting all propertied from the base while allowing overrides.

> - Drag a prefab instance from the Hierarchy window to the Project window, Unity will prompt to create a new variant or a new prefab.
> - To enter prefab mode, double click the prefab in the project window.

**Key Benefits and Features**
- *Reusability:* Ideal for repeated game objects like enemies, UI elements, or props. It also supports nesting (prefabs inside prefabs) and variants for slight variations without needing to change the base prefab.
- *Overrides and Editing:* It allows you to edit the instances locally, any overrides appear in bold. You can use "Apply All" to push changes upstream, or "Revert" to sync with the source. Prefab mode isolates editing.
- *Runtime Use:* Prefabs can be instantiated via script (e.g., `Instantiate(prefabPrefab)`), which can be used to spawn bullets, loot, or procedural objects dynamically.

**Usage Examples:**
- Variants can base on other variants for hierarchies (e.g., Enemy > Strong Enemy > Fast Enemy), streamlining variations like enemy types without duplicating assets. 
- Use "Apply All" on instances to propagate overrides upstream or "Revert" to sync with the base.