# Definition
An actor used for ranged attacks.  
It triggers an effect upon collision with another target.

* **Examples**  
Bullet, Arrow, Missile

---

# Projectile Actor Creation Guide

Create an actor blueprint class by inheriting from `RsProjectile`.

## Collision & Visual

<img alt="image" src="https://github.com/user-attachments/assets/3f27c576-2b7a-412e-b81e-e6c2c62e2e99" />

* **Collision**: A component used to check collision detection with targets. Set an appropriate sphere size.
* **Arrow**: This indicates the direction the projectile is moving. It is not visible during gameplay.
* **Projectile Movement**: A component that handles the movement of the projectile.
  * **Initial Speed**: Initial speed of projectile.
  * **Max Speed**: Limit on speed of projectile.
  * **Is Homing Projectile**: If true, projectile will accelerate to target.  
  etc.

Add visual components using the Mesh or Niagara effects of your choice.

## Effect on Hit

<img alt="image" src="https://github.com/user-attachments/assets/b2e3f045-f392-481c-b7d0-903a9bf94258" />

An effect that is applied upon collision with another target.  
You can either use a GE asset directly or reference an effect data table.

> ℹ️ For more details on Effect, refer to [**🔗 Effect Guide**](https://github.com/Woogl/ProjectRS/wiki/Effect-Guide)  
> ℹ️ For more details on Effect table, refer to [**🔗 Effect Table Guide**](https://github.com/Woogl/ProjectRS/wiki/Effect-Table-Guide)  

## Target Filter

<img alt="image" src="https://github.com/user-attachments/assets/83152b3c-bee2-4759-aab9-c3e0e5a632da" />

You can filter the targets to which an effect is applied based on team conditions or tag conditions.  
Handles filtering for effect application targets using team and tag conditions.
* **Max Effect Apply Count**: Limit on effect application counts (0 means no limit).


> ℹ️ For more details on Target filter, refer to [**🔗 Targeting Guide**](https://github.com/Woogl/ProjectRS/wiki/Targeting-Guide)  

---

# Projectile Spawn Guide

<img alt="image" src="https://github.com/user-attachments/assets/c99af5b5-c315-4874-9e03-de7c784e5eb6" />

Use `AN_SpawnProjectile` in the ability montage to define the timing at which the projectile is spawned.

* **Projectile Class**: Projectile to spawn.
* **Spawn Socket Name**: The socket on the skeletal mesh from which the projectile is spawned.

---

_End Of Document_