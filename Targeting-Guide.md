# Definition
The act of searching for targets in range that meet certain conditions.

* **Examples**  
Attack, Lock-on

---

# How to Use

## Anim Notifies

The Anim Notifies below support targeting.  
* `AN_HitScan`, `ANS_HitTrace`, `AN_WeaponScan`, `ANS_WeaponTrace`, `AN_EventToTarget`, `AN_LockOn`, `ANS_TurnAround`, `ANS_MoveTo`, `AN_TeleportTo`

<img alt="image" src="https://github.com/user-attachments/assets/46a38834-05b5-44ef-a83d-c7e959d1adbd" />

To find an appropriate targeting target, you need to configure the parameters described below.

## Basic Parameters

These are the default input values required to execute targeting.

<img alt="image" src="https://github.com/user-attachments/assets/c82eefa7-5f32-4916-96f3-0a4f28b4280b" />

* **Shape**  
Information about the targeting area. Enter the shape type (Box / Sphere / Capsule) and size (Half Extent).

* **Collision**  
Information about the detection (Overlap) method. Enter the Collision Object Type and Collision Channel.

* **Filter**  
Information for filtering detected results. Filtering is possible by team and tags.

* **Sorter**  
Information for sorting detected results. You can sort in ascending/descending order by distance to the target or by tags the target has.

## Additional Parameters

Parameters additionally required by some AnimNotifies.

* **Socket Name**  
Used when targeting relative to a specific socket on the character mesh.

* **Offset**  
Used when you need fine adjustments to the targeting area (position, rotation, size).

* **Substeps**
The number of additional targeting executions between the previous frame and the current frame.  
Prevents tunneling where the targeting area skips over targets when FPS drops.  
Higher values allow more precise targeting, but overly large values may cause performance load.

> 🖼️ **When Substeps = 0 (using t.MaxFPS 5 cheat)**
> <img alt="image" src="https://github.com/user-attachments/assets/5f3d1f34-fbf3-4766-8609-5090e9d8991f" />

> 🖼️ **When Substeps = 8 (using t.MaxFPS 5 cheat)**
> <img alt="image" src="https://github.com/user-attachments/assets/f500c5db-c04b-4235-8c9e-b46b0026fff4" />


# Main APIs

<img alt="image" src="https://github.com/user-attachments/assets/d9019700-7cb3-4acd-84a9-3398d0e3878b" />

---

# Debug Cheats

**rs.Targeting.ShowDebug [0/1]**

Outputs/displays the targeting range.
Displays the range in green on successful detection, and red on failure.

**rs.Targeting.DebugTime [Sec]**

Sets how long the targeting range stays visible when displayed.
Default duration is 0.5 seconds.

---

*End of Document*