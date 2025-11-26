# UI Layer Structure

Our game UI is managed in layers, and each layer displays one Activatable Widget.  
When you close a UI that occupies a layer, the previously opened UI in the same layer reopens.

<img alt="image" src="https://github.com/user-attachments/assets/c3ee938f-b23c-4b22-9e91-9a85e324146b" />

* `UI.Layer.Game` : The lowest layer, used to display HUD-like elements.
* `UI.Layer.GameMenu` : A layer for UI shown together with the HUD, such as quickslots.
* `UI.Layer.Menu` : Used for full-screen UIs that take over the HUD, like party setup or quest journal.
* `UI.Layer.Modal` : Used for pop-up windows and similar modal UI.

---

# RsActivatableWidget

`RsActivatableWidget` is the base class for widgets that can be shown on a UI.Layer.  
It lets you define values/settings applied while the UI is active.

<img alt="image" src="https://github.com/user-attachments/assets/a1c756a8-9020-4cb7-84d1-8eaba588a882" />

## Input Settings
Depending on InputConfig, input reception and mouse cursor visibility are automatically changed.
* `Default` : Not set. Input mode is determined by another `RsActivatableWidget`.
* `Game` : Receives input only from the game. Mouse cursor is hidden.
* `GameAndMenu` : Receives input from both the game and UI. Mouse cursor is hidden.
* `Menu` : Receives input only from the UI. Mouse cursor is shown.

## Back / Cancel Handling
<img alt="image" src="https://github.com/user-attachments/assets/daa7f22c-925b-4b49-b8ab-9ace503d305b" />

If Is Back Handler is checked, pressing the Esc key closes the UI.

---

# How to Display and Hide UI in a Layer
To open UI, use `PushContentToLayerForPlayer()` to place it on the appropriate layer.  
To close UI, use `PopContentFromLayer()` or `DeactivateWidget()`.  
<img alt="image" src="https://github.com/user-attachments/assets/4b8a1762-20ed-494d-93c8-2099659536b4" />

---

**End of Document**