To follow a player Game Object with the [[Cinemachine]], we can set it up as follows:
- In the inspector view of the `CinemachineCamera` Game Object, we have to modify the settings of the [[Cinemachine Camera]] component.
- In the `CinemachineCamera` component, set the position control option found in the procedural components section to position composer.
- This will add a new component to the `CinemachineCamera` Game Object called [[Cinemachine Position Composer]].
- The camera will need to follow a target and hence, set the tracking target to the desired game object (Lens -> Tracking Target -> Set to the player Game Object).
# Detailed Explanation
**Component Setup**
- In the `Cinemachine` Virtual Camera's Inspector, navigate to **Procedural Components** > **Position Control** and select **Position Composer** from the dropdown. 
- This adds a new Position Composer module that positions the camera to keep the tracking target (player) at a specific screen location, using damping for smooth movement without affecting rotation.

**Tracking Target Assignment**
- Within the new `CinemachineCamera` Component, go to **Lens** > **Tracking Target** and assign the player `GameObject`. 
- This defines the object to follow, with options like Target Offset for precise point-of-interest tracking and Screen Position to offset it from screen center (e.g., for side-scrolling views).

**Result**
- The camera now dynamically adjusts its X-Y position to maintain the player in the defined dead zone or screen area, ideal for 2D/orthographic top-down or side-view games. 
- Combine with damping values for responsive yet non-jittery following.