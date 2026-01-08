- `GameManager` script serves as a centralized controller for global game state and systems, often implemented as a singleton for persistent access across scenes.
- It coordinates high-level logic that individual objects shouldn't handle, maintaining clean separation of concerns.

**Core Responsibilities**
- **Game state management**: Paused, Playing, `GameOver`, Victory states
- **Scene transitions**: `LoadLevel(NextLevel)`, `RestartGame()`
- **Global data**: Score, lives, player progress, high scores
- **System coordination**: `AudioManager`, `UIManager`, `InputManager` initialization
- **Event dispatching**: `GameOver` event triggers UI, sound, save systems

**Implementation of the `GameManager` class**
```C#
using System;
using System.Collections.Generic;
using Unity.Cinemachine;
using UnityEngine;

public class GameManager : MonoBehaviour
{
    private static int levelNumber = 1;
    private static int totalScore = 0;

    public static void ResetStaticData()
    {
        levelNumber = 1;
        totalScore = 0;
    }
  
    [SerializeField] private List<GameLevel> gameLevelList;
    [SerializeField] private CinemachineCamera cinemachineCamera;

    public static GameManager Instance { get; private set; }

    private int score;
    private float time;
    private bool isTimerActive;

    public event EventHandler OnGamePaused;
    public event EventHandler OnGameUnpaused;

    public void Awake()
    {
        Instance = this;
    }

    private void Start()
    {
        Lander.Instance.OnCoinPickup += Lander_OnCoinPickup;
        Lander.Instance.OnLanded += Lander_OnLanded;
        Lander.Instance.OnStateChanged += Lander_OnStateChanged;

        GameInput.Instance.OnMenuButtonPressed += GameInput_OnMenuButtonPressed;
  
        LoadCurrentLevel();
    }

    private void GameInput_OnMenuButtonPressed(object sender, System.EventArgs e)
    {
        PauseUnpauseGame();
    }

    private void Update()
    {
        if(isTimerActive)
        {
            time += Time.deltaTime;
        }
    }  

    private void LoadCurrentLevel()
    {
        GameLevel gameLevel = GetGameLevel();
        GameLevel spawnedGameLevel = Instantiate(gameLevel, Vector3.zero, Quaternion.identity);
        Lander.Instance.transform.position = spawnedGameLevel.GetLanderStartPosition();
        cinemachineCamera.Target.TrackingTarget = spawnedGameLevel.GetCameraStartTargetPosition();      CinemachineCameraZoom2D.Instance.SetTargetOrthofraphicSize(spawnedGameLevel.GetZoomedOutOrthographicSize());
    }

    private GameLevel GetGameLevel()
    {
        foreach (GameLevel gameLevel in gameLevelList)
        {
            if (gameLevel.GetLevelNumber() == levelNumber)
            {
                return gameLevel;
            }
        }
        return null;
    }

    private void Lander_OnCoinPickup(object sender, System.EventArgs e)
    {
        AddScore(500);
    }
    
    private void Lander_OnLanded(object sender, Lander.OnLandedEventArgs e)
    {
        AddScore(e.score);
    }

    private void Lander_OnStateChanged(object sender, Lander.OnStateChangedEventArgs e)
    {
        isTimerActive = e.state == Lander.State.Normal;

        if(e.state == Lander.State.Normal)
        {
            cinemachineCamera.Target.TrackingTarget = Lander.Instance.transform;
            CinemachineCameraZoom2D.Instance.SetNormalOrthographicSize();
        }
    }

    public void AddScore(int addScoreAmount)
    {
        score += addScoreAmount;
        Debug.Log(score);
    }

    public int GetScore()
    {
        return score;
    }

    public float GetTime()
    {
        return time;
    }

    public int GetLevelNumber()
    {
        return levelNumber;
    }

    public int GetTotalScore()
    {
        return totalScore;
    }

    public void GoToNextLevel()
    {
        levelNumber++;
        totalScore += score;

        if(GetGameLevel() == null)
        {
            SceneLoader.LoadScene(SceneLoader.Scene.GameOverScene);
        } else
        {
            SceneLoader.LoadScene(SceneLoader.Scene.GameScene);
        }
    }

    public void RetryLevel()
    {
        SceneLoader.LoadScene(SceneLoader.Scene.GameScene);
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
# Loading Levels
## Loading The Current Level
`GameLevel` script for managing the game levels and operations to expose the levels to other scripts:
```C#
using UnityEngine;

public class GameLevel : MonoBehaviour
{
    [SerializeField] private int levelNumber;
    [SerializeField] private Transform landerStartPositionTransform;
    [SerializeField] private Transform cameraStartTargetTransform;
    [SerializeField] private float zoomedOutOrthographicSize;

    public int GetLevelNumber()
    {
        return levelNumber;
    }

    public Vector3 GetLanderStartPosition()
    {
        return landerStartPositionTransform.position;
    }

    public Transform GetCameraStartTargetPosition()
    {
        return cameraStartTargetTransform;
    }

    public float GetZoomedOutOrthographicSize()
    {
        return zoomedOutOrthographicSize;
    }
}
```

Method inside the `GameManger` script to load the current level:
```C#
private void LoadCurrentLevel()
    {
        GameLevel gameLevel = GetGameLevel();
        GameLevel spawnedGameLevel = Instantiate(gameLevel, Vector3.zero, Quaternion.identity);
        Lander.Instance.transform.position = spawnedGameLevel.GetLanderStartPosition();
        cinemachineCamera.Target.TrackingTarget = spawnedGameLevel.GetCameraStartTargetPosition();
        CinemachineCameraZoom2D.Instance.SetTargetOrthofraphicSize(spawnedGameLevel.GetZoomedOutOrthographicSize());
    }
```

`GameLevel gameLevel = GetGameLevel();`
- Calls `GetGameLevel()` to get a `GameLevel` object and stores in the `gameLevel` variable.
****
`GameLevel spawnedGameLevel = Instantiate(gameLevel, Vector3.zero, Quaternion.identity);`
- Creates an instance of that `GameLevel` in the scene using `Instantiate`.
- Places it at position `Vector3.zero` (the world origin, i.e., coordinates (0,0,0)(0,0,0)).
- Uses `Quaternion.identity` for rotation (no rotation).
- Stores the instantiated level in `spawnedGameLevel`.
****
`Lander.Instance.transform.position = spawnedGameLevel.GetLanderStartPosition();`
- Accesses the singleton `Lander`.
- Sets its position to the starting position defined by the level, returned by `GetLanderStartPosition()` on `spawnedGameLevel`.
****
`cinemachineCamera.Target.TrackingTarget = spawnedGameLevel.GetCameraStartTargetPosition();`
- Uses a Cinemachine-based camera controller (`cinemachineCamera`).
- Sets its `TrackingTarget` to whatever position or transform the level says the camera should focus on, via `GetCameraStartTargetPosition()`.
****
`CinemachineCameraZoom2D.Instance.SetTargetOrthofraphicSize(spawnedGameLevel.GetZoomedOutOrthographicSize()); }`
- Accesses a singleton `CinemachineCameraZoom2D`, which handles 2D zoom.
- Sets the camera’s target orthographic size (zoom level) based on the level’s zoom setting via `GetZoomedOutOrthographicSize()`.
## Loading Next Level
The button for next level will be enabled after landing or crashing. Therefore, logic for whether to load the next level or retry will be handled by the `LandedUI` script as it is part of the visuals. However, the logic to actually load the level is handled by the `GameManager` script.
```C#
using System;
using TMPro;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;

public class LandedUI : MonoBehaviour
{
    [SerializeField] private TextMeshProUGUI titleTextMesh;
    [SerializeField] private TextMeshProUGUI statsTextMesh;
    [SerializeField] private TextMeshProUGUI nextButtonTextMesh;
    [SerializeField] private Button nextButton;

    private Action nextButtonClickAction;

    private void Awake()
    {
        nextButton.onClick.AddListener(() =>
        {
            nextButtonClickAction();
        });
    }

    private void Start()
    {
        Lander.Instance.OnLanded += Lander_OnLanded;
        Hide();
    }

    private void Lander_OnLanded(object sender, Lander.OnLandedEventArgs e)
    {
        if(e.landingType == Lander.LandingType.Success)
        {
            titleTextMesh.text = "SUCCESSFUL LANDING!";
            nextButtonTextMesh.text = "CONTINUE";
            nextButtonClickAction = GameManager.Instance.GoToNextLevel;
            // loads the next level on successful landing using the GameManager
        }
        else
        {
            titleTextMesh.text = "<color=#ff0000>CRASH!</color>";
            nextButtonTextMesh.text = "RETRY";
            nextButtonClickAction = GameManager.Instance.RetryLevel;
            // reloads the current level using the GameManager
        }

        statsTextMesh.text = 
            Mathf.Round(e.landingSpeed * 2f) + "\n" +
            Mathf.Round(e.dotVector * 100f) + "\n" +
            "x" + e.scoreMultiplier + "\n" +
            e.score;

        Show();
    }

    private void Show()
    {
        gameObject.SetActive(true);
        nextButton.Select();
    }

    private void Hide()
    {
        gameObject.SetActive(false);
    }
}
```

Inside, the `GameManager` script, the following methods handle the logic for moving to next level or to retry the level:
```C#
public void GoToNextLevel()
{
	levelNumber++;
	totalScore += score;

	if(GetGameLevel() == null)
	{
		SceneLoader.LoadScene(SceneLoader.Scene.GameOverScene);
	} else
	{
		SceneLoader.LoadScene(SceneLoader.Scene.GameScene);
	}
}

public void RetryLevel()
{
	SceneLoader.LoadScene(SceneLoader.Scene.GameScene);
}
```
