```C#
public class MyCodeStyle : MonoBehaviour {
	// Constants: UpperCase SnakeCase
	public const int CONSTANT_FIELD = 56;
	
	// Properties: Pascal Case
	public static MyCodeStyle Instance { get; private set; }
	
	// Events: Pascal Case
	public event EventHandler OnSomethingHappened;
	
	//Fields: camelCase
	private float memeberVariable;
	
	// Function Names: Pascal Case
	private void Awake() {
		Instance = this;
		DoSomething(10f);
	}
	
	//Function Params: camelCase
	private void DoSomething(float time) {
		// Do Something
		memberVariable = time + Time.deltaTime;
		if(memberVariable > 0) {
			// Do something else...
		}
	}
}
```