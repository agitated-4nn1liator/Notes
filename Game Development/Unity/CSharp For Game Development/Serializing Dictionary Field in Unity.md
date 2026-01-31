Unity doesn't serialize dictionary in the Editor even after using the `[SerializeField]`.

We can achieve the same result by following the below approach:

```C#
using UnityEngine;
public class PlayerResources : MonoBehaviour {
    private enum ResourceType {
        Stone,
        Wood,
        Gold
    }

    [SerializeField] private Dictionary<ResourceType, int> resourceTypeAmountDictionary;

    [Serializable] public class ResourceTypeAmount {
        public ResourceType resourceType;
        public int amount;
    }

    [SerializeField] private List<ResourceTypeAmount> resourceTypeAmountList;

    private void Awake() {
        resourceTypeAmountDictionary = new Dictionary<ResourceType, int>();

        foreach(ResourceTypeAmount resourceTypeAmount in resourceTypeAmountList) {
            resourceTypeAmountDictionary[resourceTypeAmount.resourceType] = resourceTypeAmount.amount;
        }

        Debug.Log("Dictionary:");
        foreach(ResourceType resourceType in resourceTypeAmountDictionary.Keys) {
            Debug.Log(resourceType + ": " + resourceTypeAmountDictionary[resourceType]);
        }
    }
}
```
