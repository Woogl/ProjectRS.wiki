# Basic Concept of MVVM
MVVM (Model–View–ViewModel) is a design pattern you can use when developing UI.

<img alt="image" src="https://github.com/user-attachments/assets/fb311a07-0b38-4f90-a092-6a4829591d1a" />

### Model  
* Handles the game’s business logic.
  * Example: `RsGameplayAbility`

### View 
* Handles the game’s presentation logic.
  * Example: `WBP_SkillButton`

### ViewModel  
* Passes values from the Model to the View through data binding.
  * Example: `RsAbilityViewModel`

## Advantages of MVVM
### Separation of Concerns
* Business logic and presentation logic are completely separated, which makes maintenance and collaboration easier.  
* Because UI cannot directly access the business logic, the chance of bugs is reduced.  
* It removes complex logic from widget code or Blueprints.  

### Better Performance  
* Traditional widget property binding runs every tick even when updates aren’t needed, wasting performance.  
* MVVM view binding uses Field Notify so it updates only when necessary, giving better performance.  
* Data binding also shortens value-access logic and minimizes type casting.

### Reusability 
* ViewModels are not tied to a specific UI.  
* So a well-designed ViewModel can be reused across multiple UIs to speed up development.  
* You can also combine multiple ViewModels within one UI to display different kinds of information.

---

# ViewModel Development Guide

> ⚠️ A Model must never reference a ViewModel!!! ⚠️

## Types of ViewModels
### 1. Singleton ViewModel
* Only one instance exists, and widgets share the same ViewModel.
  * Example: `RsPartyViewModel`, `RsBattleViewModel`
* Use Resolver as the Creation Type.
  * Example: `RsPartyViewModelResolver`

### 2. Non-Singleton ViewModel
* Multiple instances can be created, and each widget creates the ViewModel it needs.
  * Example: `RsCharacterViewModel`, `RsAbilityViewModel`
* Use Manual as the Creation Type.

## Required Functions to Implement
### Creation Function
**1. Singleton ViewModel**  
* Create a class inheriting from `MVVMContextResolver` and override `CreateInstance()`.
* If an existing singleton ViewModel instance already exists, reuse it.

**2. Non-singleton ViewModel**
* Create a factory function like `Create…ViewModel()` that takes the Model as an argument.

### Initialize / Deinitialize
* `Initialize()` : Find and bind required delegates from the Model.
* `Deinitialize()`: Unbind all delegates that were used.

### Getter / Setter
* `Getter` : View binding interface used by widgets.
* `Setter` : Each Setter requests data updates to the appropriate Getter via Field Notify.

## Data Bindings

1. Open widget blueprint.  
2. Add appropriate ViewModel in widget blueprint.  
3. Choose target widget as a data destination.
4. Bind ViewModel's data getter function as a binding source.  
5. Set bind direction. I usually use `One way to widget` or `One time to widget`.

<img alt="image" src="https://github.com/user-attachments/assets/abd936a6-79dd-4ed9-9292-a664eddfef0d" />

### One way to widget
Updates data that needs runtime refresh.  
Can be used only on Field Notify functions or variables.

### One time to widget
Used for data that only needs to be set once when the UI is created.

> ℹ️ For how to use this in Unreal Engine, refer to the document : [**UMG Viewmodel - UE5 document 🔗**](https://dev.epicgames.com/documentation/en/unreal-engine/umg-viewmodel-for-unreal-engine)

## Other Guidelines
* When designing ViewModel classes, it’s recommended to split them into reusable pieces.
* It’s also good to create a Composite ViewModel that bundles multiple ViewModels together.
  * Example: `RsCharacterViewModel` includes `RsHealthSetViewModel` for that character, etc.
* Getters should process data into forms that can be directly bound in WBP.
* `MVVMConversionLibrary` : Type-converting library for view binding.
* If you can’t get necessary delegates from the Model, you may use Tick binding.
  * Example: cooldown display in `RsAbilityViewModel`
* When needed, a ViewModel can request changes from the Model.
  * Example: `RsAbilityViewModel::TryActivateAbility()`

---

*End of Document*