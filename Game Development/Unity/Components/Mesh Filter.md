- It holds a reference to a 3D mesh asset and passes its geometry data (vertices, edges, and faces) to the [[Mesh Renderer]] component.
- It can be thought of as the physical shape of the object, while the renderer can be thought of as the paint that makes it visible in the scene.

> A mesh filter does not draw anything on its own. It requires a Mesh Renderer component on the same Game Object in order to display it in the scene.
> If either of the components are removed from the object, the game object becomes invisible.

> [! Deformable Meshes]
> While working with the animated characters that use bones, do not use a mesh filter. Instead, use a single Skinned mesh renderer component which handles both tasks.
# Properties
The mesh filter component has a single property in the inspector window - Mesh.
- It is a reference to the 3D mesh asset (e.g., Cube, Sphere, or a custom `.fbx / .obj` model).
# Swapping Meshes Using Scripting API
We can also swap meshes at runtime using the Unity Scripting API.
1. **Swapping the mesh via code**
```C#
using UnityEngine;

public class SwapMesh : MonoBehaviour
{
    // Assign the new mesh in the Unity Inspector
    public Mesh newMeshShape; 

    void Start()
    {
        // Get the Mesh Filter component from the GameObject
        MeshFilter meshFilter = GetComponent<MeshFilter>();

        if (meshFilter != null && newMeshShape != null)
        {
            // Assign the new geometric data
            meshFilter.mesh = newMeshShape; 
        }
    }
}
```
2. **Generating a Mesh procedurally:** While generating procedural geometry from scratch, you must assign the dynamically created `Mesh` to the `MeshFilter.mesh` property.
```C#
using UnityEngine;

[RequireComponent(typeof(MeshFilter), typeof(MeshRenderer))]
public class CreateTriangle : MonoBehaviour
{
    void Start()
    {
        Mesh mesh = new Mesh();
        mesh.name = "ScriptedTriangle";

        // Define the geometry shape layout
        mesh.vertices = new Vector3[] { new Vector3(0, 0, 0), new Vector3(0, 1, 0), new Vector3(1, 1, 0) };
        mesh.triangles = new int[] { 0, 1, 2 };

        // Apply it to the component to make it visible
        GetComponent<MeshFilter>().mesh = mesh;
    }
}
```
