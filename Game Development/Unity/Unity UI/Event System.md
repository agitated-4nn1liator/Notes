The Event System is a way of sending events to objects in the application based on input, be it keyboard, mouse, touch, or custom input. The Event System consists of a few components that work together to send events.

When you add an Event System component to a `GameObject` you will notice that it does not have much functionality exposed, this is because the Event System itself is designed as a manager and facilitator of communication between Event System modules.

The primary roles of the Event System are as follows:

- Manage which `GameObject` is considered selected
- Manage which Input Module is in use
- Manage `Raycasting` (if required)
- Updating all Input Modules as required
# Input Modules
An Input Module is where the main logic of how you want the Event System to behave lives, they are used for:
- Handling Input
- Managing event state
- Sending events to scene objects.

Only one Input Module can be active in the Event System at a time, and they must be components on the same `GameObject` as the Event System component.
An example of the pre-configured (default) Input Module is **Input System UI Input Module**.

If you want to write a custom Input Module, send events supported by existing UI components in Unity. To extend and write your own events, see the [Messaging System](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/MessagingSystem.html) documentation.