- They are the functional units attached to every [[Game Objects]] that define the behavior and appearance of the object. A single `GameObject` can have multiple components attached to it.
-  The component must be in the same project as the `GameObject` you want to attach it to.
- The editor can not search for components from other projects, scripts that are not attached to the project and the packages that haven't been added to the project.

> We can use built-in components or make our own custom components using Unity Scripting API.

**Custom Components:** You can create your own custom components by writing C# scripts that inherit from [[MonoBehaviour]] class. These scripts can implement unique game logic, control interactions, and manage custom data.

**For example:**
- To make a character move, you can attach a `RigidBody` component to the player character for physics and add a custom C# script for input handling and movement logic.
- To display a 2D image, you would add a Sprite Renderer component and assign a Sprite to it.
# Component Class
- It is the base class for everything attached to the `GameObject`.
- You wouldn't need to directly create a component. Instead, you write scripts and attach the script to a `GameObject`.
## Properties
- `gameObject` - The `GameObject` this component is attached to.
- `tag` - The tag of this `GameObject`.
- `transform` - The transform component attached to thus game object.
## Public Methods
| **Method**                | Description                                                                                                                         |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `BroadcastMessage`        | Calls the method named methodName on every MonoBehaviour in this game object or any of its children.                                |
| `CompareTag`              | Checks the GameObject's tag against the defined tag.                                                                                |
| `GetComponent`            | Gets a reference to a component of type T on the same GameObject as the component specified.                                        |
| `GetComponentInChildren`  | Gets a reference to a component of type T on the same GameObject as the component specified, or any child of the GameObject.        |
| `GetComponentIndex`       | Gets the index of the component on its parent GameObject.                                                                           |
| `GetComponentInParent`    | Gets a reference to a component of type T on the same `GameObject` as the component specified, or any parent of the `GameObject`.   |
| `GetComponents`           | Gets references to all components of type T on the same GameObject as the component specified.                                      |
| `GetComponentsInChildren` | Gets references to all components of type T on the same `GameObject` as the component specified, and any child of the `GameObject`. |
| `GetComponentsInParent`   | Gets references to all components of type T on the same GameObject as the component specified, and any parent of the GameObject.    |
| `SendMessage`             | Calls the method named methodName on every MonoBehaviour in this game object.                                                       |
| `SenMessageUpwards`       | Calls the method named methodName on every MonoBehaviour in this game object and on every ancestor of the behaviour.                |
| `TryGetComponent`         | Gets the component of the specified type, if it exists.                                                                             |
| `GetInstanceID`           | Gets the instance Id of the object.                                                                                                 |
| `toString`                | Returns the name of the object.                                                                                                     |

