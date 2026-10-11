# Manipulating UI Elements Using Custom Scripts
**Example of a simple Stats UI**
![[StatsUI.png]]

The following script manipulates the above Stats UI in real time.
```C#
using TMPro;
using UnityEngine;
using UnityEngine.UI;
  
public class StatsUI : MonoBehaviour
{
    [SerializeField] private TextMeshProUGUI statsTextMesh;
    [SerializeField] private GameObject speedUpArrowGameObject;
    [SerializeField] private GameObject speedDownArrowGameObject;
    [SerializeField] private GameObject speedLeftArrowGameObject;
    [SerializeField] private GameObject speedRightArrowGameObject;
    [SerializeField] private Image fuelImage;
  
    private void Update()
    {
        UpdateStatsTextMesh();
    }

    private void UpdateStatsTextMesh()
    {
        speedUpArrowGameObject.SetActive(Lander.Instance.GetSpeedY() >= 0f);
        speedDownArrowGameObject.SetActive(Lander.Instance.GetSpeedY() < 0f);
        speedRightArrowGameObject.SetActive(Lander.Instance.GetSpeedX() >= 0f);
        speedLeftArrowGameObject.SetActive(Lander.Instance.GetSpeedX() < 0f);

        fuelImage.fillAmount = Lander.Instance.GetFuelAmountNormalized();
  
        statsTextMesh.text = GameManager.Instance.GetLevelNumber() + "\n" +
            GameManager.Instance.GetScore() + "\n" +
            Mathf.Round(GameManager.Instance.GetTime()) + "\n" +
            Mathf.Abs(Mathf.Round(Lander.Instance.GetSpeedX() * 10f)) + "\n" +
            Mathf.Abs(Mathf.Round(Lander.Instance.GetSpeedY()));
    }
}
```
# Managing Landed UI
The script to manage the Landed UI for `LuaLander` is as follows:
```C#
using System;
using TMPro;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;

public class LandedUI : MonoBehaviour
{
	// Getting the UI elements in the Landed UI
    [SerializeField] private TextMeshProUGUI titleTextMesh;
    [SerializeField] private TextMeshProUGUI statsTextMesh;
    [SerializeField] private TextMeshProUGUI nextButtonTextMesh;
    [SerializeField] private Button nextButton;

	// Listening for Button click in the UI
    private Action nextButtonClickAction;

    private void Awake()
    {
        nextButton.onClick.AddListener(() =>
        {
            nextButtonClickAction();
        });
    }

	// Hiding the UI at the Start of the level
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
        }
        else
        {
            titleTextMesh.text = "<color=#ff0000>CRASH!</color>";
            nextButtonTextMesh.text = "RETRY";
            nextButtonClickAction = GameManager.Instance.RetryLevel;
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

> [!Note]
> The Hide method is called inside Start instead of Awake. Because it we call the method in Awake the Game Object will be disabled and Start will never run failing to attach the events to the object.

