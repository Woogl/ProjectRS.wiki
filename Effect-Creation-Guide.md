## Definition

An effect that influences a character’s stats or state.

* **Examples** :  
Buff effect, Hit damage effect, Bleed effect

> ❓ **Why are abilities and effects separated?**
>
> Because their roles and responsibilities are different.  
> An ability is a skill that a character actively or passively triggers, while an effect is the interaction produced by an ability.  
> As an analogy, you can think of **an ability as the "gun"** a character holds, and **an effect as the “bullet”** fired from that gun.

---

# Creation Guide

Create an Effect asset by inheriting from `RsGameplayEffect`, then edit its data.  
The prefix for Effect assets is `GE_`.

## Editing Duration Type

<img width="755" height="191" alt="image" src="https://github.com/user-attachments/assets/07d36b31-4e0b-4bc7-ad34-bf9787e280ae" />

Configure Duration "Policy", "Magnitude", and "Period" according to the effect you want to create.

* **Instant Effect** : An effect that is applied immediately and permanently. (Example: Hit damage)
  * **Duration Policy** : `Instant`

* **Duration Effect** : An effect that applies for a certain duration, after which any changed stats are restored. (Example: Buff)
  * **Duration Policy** : `Has Duration`
  * **Duration Magnitude** : Desired duration
  * **Period** : 0

* **Periodic Effect** : An effect that is repeatedly applied at a fixed interval over a certain duration. (Example: Damage over Time)
  * **Duration Policy** : `Has Duration`
  * **Duration Magnitude** : Desired duration
  * **Period** : Desired tick interval

## Editing Effect Components
Various gameplay effect components are provided to support different types of effects.

> ℹ️ If you need new features, please contact a programmer.

### Stat Modification Effect Component
Use `RsModifierDataEffectComponent` to modify the target’s stats.

<img width="548" height="199" alt="image" src="https://github.com/user-attachments/assets/16f91eee-2242-4c7c-9f67-15c78c82100d" />

If you configure it as shown in the screenshot, it will create an effect that increases the target’s `ATK` stat by `(caster’s Attack stat * 1.5) + 100`.

* **Stat** : Stat to be modified.
* **Coefficients** : Stats and coefficients referenced when calculating the modification.

### UI Data Component
Use `RsUIDataEffectComponent` to define the information displayed in the UI.

<img width="541" height="144" alt="image" src="https://github.com/user-attachments/assets/5a5c329a-bcc1-4d30-a81a-dab7da072c68" />

* **Icon** : Icon image.
* **Description** : Description text.
* **Priority** : Display priority. Smaller values are displayed further to the left.

### Damage Effect Component
Use `RsDamageEffectComponent` to create damage effects.

<img width="528" height="474" alt="image" src="https://github.com/user-attachments/assets/ac5924f5-387f-4a70-9296-b6ca7e67671e" />

* **Health Damage Coefficients** : Stats and coefficients used for health damage.
* **Stagger Damage Coefficients** : Stats and coefficients used for stagger damage.
* **Invincible Pierce** : If this value is greater than or equal to the target’s `INV` stat, the damage is applied.
* **Super Armor Pierce** : If this value is greater than or equal to the target’s `SUA` stat, a hit reaction is triggered.
* **Hit Reaction** : Hit reaction ability triggered on the target.
* **Source Hit Stop Time** : Hit stop duration applied to the caster.
* **Target Hit Stop Time**: Hit stop duration applied to the target.
* **Mana Gain** : Amount of MP the caster gains when damage is applied.
* **Ultimate Gain** : Amount of UP the caster gains when damage is applied.
* **Additional Source Effects** : Additional effects applied to the caster after damage is applied.
* **Additional Target Effects** : Additional effects applied to the target after damage is applied.
* **Damage Tags** : Tags used to identify the damage when needed.

### Conditional Effect Component
<img width="525" height="226" alt="image" src="https://github.com/user-attachments/assets/006a18db-0148-46d7-842e-826ca74b53d2" />

Use `RsCanApplyEffectComponent` to create effects that are only applied under specific conditions.

* **Stat** : Target stat to compare.
* **Comparison** : Comparison operator.
* **Value** : Value to compare against the target stat.
* **Tag Requirements** : You can also use the target’s tags as conditions.

## Cooldown Modification Component
Use `RsCooldownEffectComponent` to create effects that modify a skill’s cooldown.

<img width="532" height="113" alt="image" src="https://github.com/user-attachments/assets/be64d8fb-523e-4a70-a14d-45208887c507" />

* **Cooldown Tag** : Cooldown tag to modify.
* **Modifing Type** : Whether to add to the current cooldown (Add) or overwrite it (Set).
* **Amount** : Amount by which the cooldown value is changed.

## Event Trigger Component
Use `RsSendGameplayEventEffectComponent` to trigger an event on the target.  
This can be used to fire hit reaction abilities.

<img width="590" height="62" alt="image" src="https://github.com/user-attachments/assets/f88d4cc3-f001-4d27-bee0-61a5040dac94" />

* **Event Tag** : Event tag to trigger.

## Apply Additional Effects to Target Component
Use `Apply Additional Effects` to apply additional GEs to the target.

<img width="545" height="251" alt="image" src="https://github.com/user-attachments/assets/6cb0333e-2986-4f91-bcc7-e38f38fe0117" />

## Apply Additional Effects to Source Component
Use `RsAdditionalSourceEffectComponent` to apply GEs to the caster.
This can be used to implement additional bonuses when damage successfully hits, etc.

<img width="568" height="165" alt="image" src="https://github.com/user-attachments/assets/3fe6a99d-6dbd-4c69-a77c-c0a6546a094c" />  

## Editing Stacking Rules
Defines how stacks and durations behave when the same effect is applied multiple times.
Enter values appropriate for the desired stacking behavior.

<img width="562" height="168" alt="image" src="https://github.com/user-attachments/assets/0c1ab747-c0eb-4cd2-8bea-cb3e3c6dcbbd" />

* **None** : No stacking is used. The effect is applied each time without considering whether the same effect already exists.
  * **Stacking Type** : `None`

* **Incremental** : Each time the same effect is applied, the stack count increases by 1.  
Every time an instance of the effect expires, the stack count decreases by 1 and the duration is refreshed.
  * **Stacking Type** : `Aggregate by Target`
  * **Stack Limit Count** : Desired maximum stack count
  * **Stack Duration Refresh Policy** : `Never Refresh`
  * **Stack Period Reset Policy** : `Never Reset`
  * **Stack Expiration Policy** : `Remove Single Stack and Refresh Duration`

* **Consolidated** : Each time the same effect is applied, the stack count increases by 1 and the duration is refreshed.  
When the effect expires, all stacks are removed at once.
  * **Stacking Type** : `Aggregate by Target`
  * **Stack Limit Count** : Desired maximum stack count
  * **Stack Duration Refresh Policy** : Refresh on Successful Application
  * **Stack Period Reset Policy** : Refresh on Successful Application
  * **Stack Expiration Policy** : Clear Entire Stack

> ℹ️ Any settings not covered in this document are considered programmer-level options (Modifiers, Executions, Gameplay Cue),  
> and it is recommended not to modify them.

---

*End Of Document*