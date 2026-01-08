#ScriptingAPI [Official Documentation](https://docs.unity3d.com/6000.3/Documentation/ScriptReference/SceneManagement.SceneManager.html)

- The `SceneManager` is a static class in Unity's `UnityEngine.SceneManagement` namespace used to manage and navigate between different scenes in a game or application. 
- It provides methods to load, unload, and manage multiple scenes either synchronously or asynchronously.

**Scenes:** Scenes are a core concept in Unity, functioning as individual levels, menus, or sections of your game.
To create new scenes in your project, go to the Scenes directory in the project window.
Right click > Create > Scene > Scene.

**Scene Management:** This involves organizing these different parts, switching between them (e.g., from a main menu to a game level), and managing the resources associated with each scene.

**`using UnityEngine.SceneManagement;`**: This line is required at the top of any C# script that uses the `SceneManager` class.

**Build Profiles:** All scenes you intend to load at runtime must be added to the **Build Profiles** window (File > Build Profiles) and assigned an index. The `SceneManager` uses these indices or the scene names to load them.
# Common `SceneManager` Methods
`SceneManager.LoadScene()`
- Loads a scene by its name (string) or build index (int).
- By default, this unloads any currently active non-additive scenes. This is typical for switching between main levels.
- Example: `SceneManager.LoadScene("GameScene");`
****
`SceneManager.LoadSceneAsync()`
- Loads a scene in the background without blocking the main thread, which prevents the game from appearing frozen and allows for the implementation of loading bars.
- Example: `SceneManager.LoadSceneAsync("Level2");`
****
`SceneManager.UnloadSceneAsync()` 
- Unloads a specific scene that was loaded additively.
****
`SceneManager.GetActiveScene()` 
- Returns the currently active scene, which is useful for managing interactions when multiple scenes are loaded at once
****
`SceneManager.SetActiveScene()` 
Sets a specific loaded scene as the active one.
****
`SceneManager.MoveGameObjectToScene()`
- Moves a `GameObject` from one loaded scene to another at runtime. 
- This is crucial for objects that need to persist across scene changes (like a "Game Manager" object).

**Example Usage:**
```C#
using UnityEngine;
using UnityEngine.SceneManagement; // Required namespace

public class SceneManager : MonoBehaviour
{
    // Function to be called by a UI Button's OnClick event
    public void ChangeScene(string sceneName)
    {
        SceneManager.LoadScene(sceneName); // Loads the scene by name
    }

    // Function to load the next scene in the build index order
    public void LoadNextScene()
    {
        int currentSceneIndex = SceneManager.GetActiveScene().buildIndex;
        SceneManager.LoadScene(currentSceneIndex + 1);
    }
}
```
