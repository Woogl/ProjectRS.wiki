# Definition

Stat is an attribute owned by each character.  
It can be modified through buffs/debuffs, or skill costs.

* **Examples**  
Attack, Defense, Current HP, Max MP

---

# Attribute Table Guide

`RsAbilitySet` is a data asset that defines the stats, abilities, effects granted to each character. It uses the `ABS_` prefix.  
You can either edit stat tags and values directly in the ABS asset, or batch-edit them in a data table that uses `RsAttributeTableRow`.

<img alt="image" src="https://github.com/user-attachments/assets/2aa5ad8f-114a-45b2-8e86-3fdb4761c931" />

> ℹ️ For detailed information on Ability, refer to [**Ability Guide 🔗**](https://github.com/Woogl/ProjectRS/wiki/Ability-Guide)  
> ℹ️ For detailed information on Effect, refer to [**Effect Guide 🔗**](https://github.com/Woogl/ProjectRS/wiki/Effect-Guide)

> ⚠️ New stat can only be added via C++ code. Please contact a programmer.

---

# Coefficient Script Guide

We developed simple formula-style scripts to manage various coefficients that reference stats.  
These are especially useful in effect data tables.

## Rules
1. Basic arithmetic operators are supported. `+-*/`
2. Round brackets parentheses are supported. `()`
3. `Coefficient.@@@.Source` refers to the caster’s @@@ stat, and `Coefficient.@@@.Target` refers to the target’s @@@ stat.

## Examples
> `(Coefficient.ATK.Source * 0.8) + 150`  
> = The value obtained by multiplying the caster’s ATK stat by 0.8 and adding a constant value of 150.  

> `Coefficient.HPmax.Target - Coefficient.HPcur.Target * 0.9`  
> = The value obtained by taking the target’s lost HP and multiplying it by 0.1.  

## Coefficient Stat Tags
Registered tags in `Coefficients` can be used in coefficient scripts.

<img alt="image" src="https://github.com/user-attachments/assets/2ee9c2f1-86ab-456d-bcfe-dd0b195b8f91" />

---

# Attribute Development Guide for Programmer

The stats in our game are a type of `FGameplayAttributeData`.
You simply need to define and implement the required attributes in a class that inherits from `URsAttributeSetBase`.

* **Examples**
  * `RsHealthSet`
  * `RsAttackSet`
  * `RsSpeedSet`

<img alt="image" src="https://github.com/user-attachments/assets/dfaa4d65-9ed9-4ba4-9c12-078f0012d5ca" />

## Register Stat Tags

Gameplay Tags can be mapped to attributes and used for various purposes.  
To take advantage of this feature, you must register the tag corresponding to each attribute by calling `URsAttributeSetBase::RegisterTagToStat()` in the constructor of the attribute class.

## Register Coefficient Tags

The coefficient script parses formulas using the Gameplay tag names that correspond to coefficient stats.  
To take advantage of this feature, you must register the tag corresponding to each attribute by calling `URsAttributeSetBase::RegisterTagToCoefficient()` in the constructor of the attribute class.

---

_End of Document_