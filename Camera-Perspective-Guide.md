# Camera Perspective

Our project provide 6 different types of camera perspectives.  
You can also switch the camera perspective during gameplay.

<img alt="image" src="https://github.com/user-attachments/assets/b9f07048-db2a-4097-b28f-105a13ebfd80" />

---

# Camera Views Options

## Third-Person View

<img alt="520470925-bee48631-e435-4e3e-8c2e-04ad4dad24a5" src="https://github.com/user-attachments/assets/71eff841-dfdc-48a0-a036-032a32f992e8" />

* Examples: Genshin Impact, God of War

## First-Person View

<img alt="520471056-08dd744a-bdda-4757-bb3c-d0a498f82d56" src="https://github.com/user-attachments/assets/2d6a61e7-16e9-4ed4-8656-c3da364475b1" />

* Examples: Call of Duty, Apex Legends

## Shoulder View

<img alt="520470985-e85c5c14-9198-4994-a5b8-a07ca8c82e94" src="https://github.com/user-attachments/assets/d4069b67-1c5c-4185-8300-43cc89d7e589" />

* Examples: Dead Space, The Last of Us

## Top-Down View

<img alt="520471119-127b8ddd-26a4-46f1-ab79-222d9f7eab19" src="https://github.com/user-attachments/assets/920ba58e-5de9-4c3c-8ca2-da9f25972f56" />

* Examples: League of Legends

## Side-Scroll View

<img alt="520471094-ef34f747-d2e4-4c1c-bf0c-da4061803f0a" src="https://github.com/user-attachments/assets/1e09988e-7241-4416-acf9-97830e4752e3" />

* Examples: Dungeon Fighter Online

## Action View

![UnrealEditor-Win64-DebugGame_WuKzqCAg5U](https://github.com/user-attachments/assets/fb5b10b3-371c-4256-ad7a-81cf367688ce)

It’s used when temporary camera adjustments are needed, such as for skills or cutscenes.  

---

# Blueprints

## Animation Notify

### AN_SwitchCameraView
This is an AnimNotify used to switch the camera perspective after the specified frame.

<img alt="image" src="https://github.com/user-attachments/assets/da6e0a18-ca47-4dbe-80ca-3af1823f9666" />

* **Camera Rig** : The camera view after the change.

### ANS_ActionCamera

This is an AnimNotifyState used to temporarily switch camera perspective to Action View during an animation montage.

<img alt="image" src="https://github.com/user-attachments/assets/c65b36ab-683b-4af8-a9c4-74f0214588a5" />

* **Desired Location** : The player's camera local position in pawn space while it’s switched to Action View.
* **Desired Rotation** : The player's local rotation in pawn space while it's switched to Action View.
* **Desired FOV** : The player's FOV while it's switched to Action View.
* **Lock Look Input** : Whether to block user input for camera movement while it's switched to Action View.

## Rs Camera Library

You can access the `GameplayCameraComponent` or switch the `CameraRig` in Blueprint.

<img alt="image" src="https://github.com/user-attachments/assets/cabd1d24-6975-497c-8ddb-e80cdac42f56" />  

---

_End of Document_