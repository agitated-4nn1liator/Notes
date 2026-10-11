For managing the Game start and restarts, we can use [[Scene Manager]] as follows:
```C#
[SerializeField] private Button nextButton;

private void Awake()
{
    nextButton.onClick.AddListener(() =>
    {
        SceneManager.LoadScene(0);
    });
}
```

This script will load the Scene at the index `0`. Instead of hardcoded values, it is recommended to use `enums` in a separate `SceneLoader` script.

To verify the scene list, follow the following steps:
1. Open the Build Profiles via File > Build Profiles (alternatively, press Ctrl + Shift + B).
2. Select the Scene List and verify all the scenes are present in the list.
3. If not, select the scene in the editor and navigate to the scene list and select `Add Open Scenes` to add the scene to the scene list.
4. You can also reorder the scenes in the list to fit your desired index style.

> All the scenes in the game are being managed by the Game Manager script. It contains the logic for loading the levels. For more info, see [[Game Manager]].
