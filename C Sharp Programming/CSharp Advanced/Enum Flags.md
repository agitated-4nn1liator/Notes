`Enum` flags allow `enum` variable to store multiple values simultaneously by using bitwise operations.

To use an `enum` as a flag, 2 main components are required:
- **The `[Flags]` attribute:** This attribute is applied to the enum declaration. It doesn't change the underlying logic but improves readability, debugging, and the `ToString()` output. Without it, `Console.WriteLine()` on a combined value would output the integer value (e.g., "3"), but with it, it outputs the names of the combined flags (e.g., "Read, Write").
- **Power-of-two values:** Each individual flag value in the enum must be assigned a power of two (1, 2, 4, 8, etc.). This ensures that each value corresponds to a unique bit position in the underlying integer type, allowing for non-overlapping combinations. A value of 0 is typically used for a `None` option.
# Defining `Enum` Flags
To define `enum` flags, we can use the following syntax:
```C#
[Flags]
public enum PlayerState {
    Idle = 0,
    Standing = 1,
    Jumping = 2,
    Sprinting = 4,
    Shooting = 8
}
```
Alternatively, we can use left shift (`<<`) operator to make to code more readable:
```C#
[Flags]
public enum PlayerState {
    Idle = 0,
    Standing = 1 << 1, // 
    Jumping = 1 << 2,
    Sprinting = 1 << 3,
    Shooting = 1 << 4
}
```
# Operations With `Enum` Flags
Bitwise opeartors are used to manipulate `enum` flags:
## Add a Flag
Use the bitwise OR operator:
```C#
PlayerState playerState = PlayerState.Sprinting | PlayerState.Shooting;
playerState |= PlayerState.Jumping;
Console.WriteLine(playerState);

// Output
// Jumping, Sprinting, Shooting
```
## Remove a Flag
Use the bitwise AND with the bitwise OR operator:
```C#
PlayerState playerState = PlayerState.Sprinting | PlayerState.Shooting;
playerState &= ~PlayerState.Shooting;
Console.WriteLine(playerState);

// Output
// Sprinting
```
## Toggle a Flag
Use the bitwise XOR operator:
```C#
PlayerState playerState = PlayerState.Sprinting | PlayerState.Shooting;
playerState ^= PlayerState.Jumping;
Console.WriteLine(playerState);

// Output
// Jumping, Sprinting, Shooting
```
- If `Jumping` was set, it gets removed.
- If `Jumping` was not set, it gets added.
## Check if a Flag is Set
Use either:
```C#
bool isSprinting = playerState.HasFlag(PlayerState.Sprinting);
```
Or, 
```C#
bool isSprinting = (playerState & PlayerState.Sprinting) == PlayerState.Sprinting;
```
