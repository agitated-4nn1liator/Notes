It is recommended to keep the logic and visuals of the objects separated. In case of the `Lander` Game Object, the logic of how the lander simulates is defined in the `Lander.cs` script while the logic for visual effects are defined in another script attached to the `Lander` Game Object called the `LanderVisuals.cs`.
# Thruster Effects
To decouple the visual logic from the physical logic of the `Lander`, we'll use C# event system to manage the thruster visuals based on what actions are being performed by the `Lander`.

```C#
using System;
using UnityEngine;
using UnityEngine.InputSystem;

public class Lander : MonoBehaviour
{
    public event EventHandler OnUpForce;
    public event EventHandler OnRightForce;
    public event EventHandler OnLeftForce;
    public event EventHandler OnBeforeForce;

    private Rigidbody2D landerRigidBody2D;

    private void Awake()
    {
        landerRigidBody2D = GetComponent<Rigidbody2D>();
    }

    private void FixedUpdate()
    {
	    OnBeforeForce?.Invoke(this, EventArgs.Empty);
	    
        // Runs at fixed intervals (suited for listening to inputs where we have to hold the buttons)
        if (Keyboard.current.upArrowKey.isPressed)
        {
            float force = 700f;
            landerRigidBody2D.AddForce(force * transform.up * Time.deltaTime);
            // Firing up an event for the force
            OnUpForce?.Invoke(this, EventArgs.Empty);
        }

        if (Keyboard.current.leftArrowKey.isPressed)
        {
            float turnSpeed = +100f;
            landerRigidBody2D.AddTorque(turnSpeed * Time.deltaTime);
            // Firing up an event for the force
            OnLeftForce?.Invoke(this, EventArgs.Empty);
        }

        if (Keyboard.current.rightArrowKey.isPressed)
        {
            float turnSpeed = -100f;
            landerRigidBody2D.AddTorque(turnSpeed * Time.deltaTime);
            // Firing up an event for the force
            OnRightForce?.Invoke(this, EventArgs.Empty);
        }
    }
}
```
This script fires events based on what actions are being performed by the lander which will be used by the `LanderVisuals` script to control the thruster particle effects. The `LanderVisual` script will subscribe to these events to know if they are being activated and based on that simulate the thruster particles.

```C#
using UnityEngine;

public class LanderVisuals : MonoBehaviour
{
    // Adding references to the thruster particle systems

    [SerializeField] private ParticleSystem leftThrusterParticleSystem;
    [SerializeField] private ParticleSystem middleThrusterParticleSystem;
    [SerializeField] private ParticleSystem rightThrusterParticleSystem;

    private Lander lander;

    private void Awake()
    {
        lander = GetComponent<Lander>();
        lander.OnUpForce += Lander_OnUpForce;
        lander.OnLeftForce += Lander_OnLeftForce;
        lander.OnRightForce += Lander_OnRightForce;
        lander.OnBeforeForce += Lander_OnBeforeForce;

        // Set every thruster particle system to false
        SetEnabledThrusterParticleSystem(leftThrusterParticleSystem, false);
        SetEnabledThrusterParticleSystem(middleThrusterParticleSystem, false);
        SetEnabledThrusterParticleSystem(rightThrusterParticleSystem, false);
    }

    private void Lander_OnUpForce(object sender, System.EventArgs e)
    {
        SetEnabledThrusterParticleSystem(leftThrusterParticleSystem, true);
        SetEnabledThrusterParticleSystem(middleThrusterParticleSystem, true);
        SetEnabledThrusterParticleSystem(rightThrusterParticleSystem, true);
    }

    private void Lander_OnLeftForce(object sender, System.EventArgs e)
    {
        SetEnabledThrusterParticleSystem(rightThrusterParticleSystem, true);
    }

    private void Lander_OnRightForce(object sender, System.EventArgs e)
    {
        SetEnabledThrusterParticleSystem(leftThrusterParticleSystem, true);
    }

    private void Lander_OnBeforeForce(object sender, System.EventArgs e)
    {
        SetEnabledThrusterParticleSystem(leftThrusterParticleSystem, false);
        SetEnabledThrusterParticleSystem(middleThrusterParticleSystem, false);
        SetEnabledThrusterParticleSystem(rightThrusterParticleSystem, false);
    }

    private void SetEnabledThrusterParticleSystem(ParticleSystem particleSystem, bool enabled)
    {
        ParticleSystem.EmissionModule emissionModule = particleSystem.emission;
        emissionModule.enabled = enabled;
    }
}
```
`LanderVisuals` synchronizes thruster particle effects with lander movement by subscribing to force events from the `Lander` component. It use the C# event system (`+=` subscription) for loose coupling between Lander physics and visuals.

This script controls three `ParticleSystems` (left, middle, right thrusters) that visually represent rocket engine activity during maneuvers.

**Thruster Logic**
- **Up Force**: All three thrusters fire (`left + middle + right`) for upward thrust
- **Left Force**: Only **right** thruster activates (counter-rotation for left tilt)
- **Right Force**: Only **left** thruster activates (counter-rotation for right tilt)
- **Before Force**: All thrusters disable (cleanup/reset)

**[[Particle System]] Control**
Directly controls `ParticleSystem.emission.enabled` to instantly start/stop particle spawning without affecting existing particles.
```C#
private void SetEnabledThrusterParticleSystem(ParticleSystem ps, bool enabled)
{
    ps.emission.enabled = enabled;  // Toggle emission on/off
}
```

**Key features of Particle System used in the simulating Lander Visuals**
```C#
ParticleSystem.EmissionModule emission = particleSystem.emission;
emission.enabled = true/false;  // Controls particle spawning
```
- **Emission Module**: Controls spawn rate (0-1000+ particles/sec)
- **Lifetime**: How long each particle lives (1-5 seconds typical)
- **Start Speed/Size/Color**: Initial particle properties
- **Real-time control**: Enable/disable emission instantly for responsive effects

