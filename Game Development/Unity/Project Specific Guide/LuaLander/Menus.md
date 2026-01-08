# Main Menu
For main menu, you can create a new scene (Project->Scene->Create->Scene->Scene) and name it `MainMenuScene`
- Open the main menu scene and create a new [[Canvas]] in the hierarchy. Set up the canvas with the below settings:
	- UI Scale Mode - Scale with Screen size
	- Reference resolution - 1920 X 1080
	- Screen match mode - match width or height
	- Match - 1(Height)

**Creating the main menu UI**
- Inside the canvas, create an empty game object, name it `MainMenuUI`, and stretch the object to occupy the entire canvas.
- Press alt and then select the stretch option to set the position of the background as well to fit the entire canvas.

> After adding the main menu scene, make sure to add it to the scene list (File->Build Profiles ->Scene List) or press (Ctrl + Shift + B)

**Logic of the main menu**
- We need to have a scene loader static class to handle what scene needs to be loaded.
```C#
using UnityEngine;
using UnityEngine.SceneManagement;

public static class SceneLoader
{
	// names of the Scene must match exactly with the Scene names in the editor
    public enum Scene 
    {
        MainMenuScene,
        GameScene,
        GameOverScene
    }

    public static void LoadScene(Scene scene)
    {
        SceneManager.LoadScene(scene.ToString());
    }
}
```

The `MainMenuUI` script will handle the button events and invoke the appropriate method. Create the script and attach it to the `MainMenuUI` Object in the canvas of `MainMenuScence`.
```C#
using UnityEngine;
using UnityEngine.UI;

public class MainMenuUI : MonoBehaviour
{
    [SerializeField] private Button playButton;
    [SerializeField] private Button quitButton;

    private void Awake()
    {
        Time.timeScale = 1f;

        playButton.onClick.AddListener(() =>
        {
            GameManager.ResetStaticData();
            SceneLoader.LoadScene(SceneLoader.Scene.GameScene);
        });
        
        quitButton.onClick.AddListener(() =>
        {
            Application.Quit();
        });
    }

    private void Start()
    {
        playButton.Select();
    }
}
```

Now, we need to load the scenes using the [[Game Manager]] script once the player clicks the Start button.
# Pause Menu
For paused menu, we need to design a `PausedUI` in the `GameScene` itself. The logic for when to display the `PausedUI` will be handled by a separate script - `PausedUI.cs`. Attach this script to the `PausedUI` game object within the canvas.

We also need to create new action maps in the [[Input Actions]] Editor for the key that will handle the pausing and un-pausing of the game. The wrapper class for the input actions script will need to fire an event for when the menu button is being pressed.

```C#
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class PausedUI : MonoBehaviour
{
    [SerializeField] private Button resumeButton;
    [SerializeField] private Button mainMenuButton;
    [SerializeField] private Button soundVolumeButton;
    [SerializeField] private TextMeshProUGUI soundVolumeTextMesh;
    [SerializeField] private Button musicVolumeButton;
    [SerializeField] private TextMeshProUGUI musicVolumeTextMesh;

    private void Awake()
    {
        resumeButton.onClick.AddListener(() =>
        {
            GameManager.Instance.UnpauseGame();
        });

        mainMenuButton.onClick.AddListener(() =>
        {
            SceneLoader.LoadScene(SceneLoader.Scene.MainMenuScene);
        });
        soundVolumeButton.onClick.AddListener(() => {
            SoundManager.Instance.ChangeSoundVolume();
            soundVolumeTextMesh.text = "SOUND: " + SoundManager.Instance.GetSoundVolume().ToString();
        });
        musicVolumeButton.onClick.AddListener(() => { 
            MusicManager.Instance.ChangeMusicVolume();
            musicVolumeTextMesh.text = "MUSIC: " + MusicManager.Instance.GetMusicVolume().ToString();
        });
    }

    private void Start()
    {
        GameManager.Instance.OnGamePaused += GameManager_OnGamePaused;
        GameManager.Instance.OnGameUnpaused += GameManager_OnGameUnpaused;

        soundVolumeTextMesh.text = "SOUND: " + SoundManager.Instance.GetSoundVolume().ToString();
        musicVolumeTextMesh.text = "MUSIC: " + MusicManager.Instance.GetMusicVolume().ToString();
        Hide();
    }

    private void GameManager_OnGamePaused(object sender, System.EventArgs e)
    {
        Show();
    }

    private void GameManager_OnGameUnpaused(object sender, System.EventArgs e)
    {
        Hide();
    }

    private void Show()
    {
        gameObject.SetActive(true);
        resumeButton.Select();
    }

    private void Hide()
    {
        gameObject.SetActive(false);
    }
}
```

Now, the actual logic for pausing and unpausing the game will be handled by the [[Game Manager]].
The specific lines that handle the logic are:
```C#
using System;
using System.Collections.Generic;
using Unity.Cinemachine;
using UnityEngine;

public class GameManager : MonoBehaviour
{
    private float time;
    private bool isTimerActive;

    public event EventHandler OnGamePaused;
    public event EventHandler OnGameUnpaused;

    private void Start()
    {
        GameInput.Instance.OnMenuButtonPressed += GameInput_OnMenuButtonPressed;
    }

    private void GameInput_OnMenuButtonPressed(object sender, System.EventArgs e)
    {
        PauseUnpauseGame();
    } 

    public void PauseUnpauseGame()
    {
        if(Time.timeScale == 1f)
        {
            PauseGame();
        }
        else
        {
            UnpauseGame();
        }
    }

    public void PauseGame()
    {
        Time.timeScale = 0f;
        OnGamePaused?.Invoke(this, EventArgs.Empty);
    }

    public void UnpauseGame()
    {
        Time.timeScale = 1f;
        OnGameUnpaused?.Invoke(this, EventArgs.Empty);
    }
}
```

**Input Trigger**
In `Start()`, it subscribes to `GameInput.Instance.OnMenuButtonPressed` (an Input System event from a menu button like Escape or Start). When fired, `GameInput_OnMenuButtonPressed()` calls the toggle method.

## `Time.timeScale`
The pausing/unpausing logic uses Unity's `Time.timeScale` and event-driven input handling to toggle game state cleanly.

The core toggle happens in `PauseUnpauseGame()`: it checks `Time.timeScale == 1f` (normal speed) to decide whether to pause or un-pause. When `1f`, it calls `PauseGame()`; otherwise `UnpauseGame()`.

- `Time.timeScale` controls the speed of time across the entire Unity game, scaling all time-dependent systems.
- The property scales how time passes relative to real-world time. 
- At `1.0f` (default), game time matches real time perfectly. 
- Values above 1 speed up the game (e.g., `2.0f` = double speed); values below 1 slow it down (e.g., `0.5f` = half speed). 
- Setting it to `0f` freezes most game logic, creating a pause effect.

**What gets affected**
- `Update()` and most MonoBehaviour methods: `Time.deltaTime` gets multiplied by `timeScale`, so movement, animations, and scripts slow/stop proportionally.
- Physics (`FixedUpdate()`, `rigidbodies`): Also scaled via `Time.fixedDeltaTime`.
- Audio pitch and particle systems: Affected unless using `UnscaledTime` variants.
- **Unaffected**: `Time.unscaledDeltaTime`, editor UI, and manual frame-rate dependent code.

