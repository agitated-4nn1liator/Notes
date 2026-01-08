`ParticleSystem` is Unity's component for creating visual effects like fire, smoke, explosions, and thruster flames by simulating thousands of tiny sprites or meshes called "particles."
Each particle has properties like position, velocity, lifetime, size, color, and rotation that evolve over time according to configurable modules.

```text
GameObject
└── ParticleSystem Component
    ├── Main Module (duration, looping, start lifetime, etc.)
    ├── Emission Module (particle spawn rate)
    ├── Shape Module (emission area: cone, sphere, etc.)
    └── Renderer Module (material, sorting)
```

