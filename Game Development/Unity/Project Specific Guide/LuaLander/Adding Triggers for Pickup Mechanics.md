Triggers are essential for making a Game Object ignore a [[Rigidbody]] entirely but still let the engine know that the Object has come in contact with a collider, essentially making the collider a trigger.
For pickup mechanics, such as fuel pickups in the project `LuaLander`, we can use the `isTrigger` option on the `Rigidbody2D` attached to the fuel game object.

**Methods for triggers** - have separate 3D and 2D version (similar to `OnCollision` methods)

| **Method**       | **Description**                                                                                                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `OnTriggerEnter` | Called when a Collider with the Collider.isTrigger property overlaps another Collider.                                                                                               |
| `OnTriggerExit`  | `OnTriggerExit` is called when the Collider other has stopped touching the trigger.                                                                                                  |
| `OnTriggerStay`  | `OnTriggerStay` is called almost all the frames for every Collider other that is touching the trigger. The function is on the physics timer so it won't necessarily run every frame. |
**Usage Example in the project**
```C#
// In the lander script
private void OnTriggerEnter2D(Collider2D collider2D)
{
    if (collider2D.gameObject.TryGetComponent(out FuelPickup fuelPickup)) 
    // here FuelPickup is another monobehavior script which is attached to the FuelPickup GameObject in the Unity Editor
    {
        float addFuelAmount = 10f;
        fuelAmount += addFuelAmount;
    }
}
```
