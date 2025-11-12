# Definition

Stat is an attribute owned by each character.  
It can increase or decrease through buffs/debuffs, resource consumption, or growth.

* **Examples**  
Attack, Defense, Current HP, Max MP

---

# Ability Set Guide
`RsAbilitySet` is a data asset that defines the stats, abilities, effects granted to each character. It uses the `ABS_` prefix.  
You can either edit stat tags and values directly in the ABS asset, or batch-edit them in a data table that uses `RsAttributeTableRow`.

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/2aa5ad8f-114a-45b2-8e86-3fdb4761c931" />

> ℹ️ For detailed information on Ability, refer to [**Ability Guide 🔗**](https://github.com/Woogl/ProjectRS/wiki/Ability-Guide)  
> ℹ️ For detailed information on Effect, refer to [**Effect Guide 🔗**](https://github.com/Woogl/ProjectRS/wiki/Effect-Guide)

---

# Stat Tag Guide

> ⚠️ New `GameplayAttribute` classes can only be added via C++ code. Please contact a programmer.

Mappings between stat tags and attribute is required.  
Stat tags are used during the initialization process of `RsAbilitySystemComponent`.

<img width="866" height="731" alt="image" src="https://github.com/user-attachments/assets/ba3a1409-a63f-428f-b7a6-4d9768489ae6" />

---

# Coefficient Script Guide

We support simple formula-style scripts to manage various expressions that reference stats.  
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

## Supported Coefficient Stats
Registered tags in `Coefficients` can be used in scripts.

<img width="880" height="322" alt="image" src="https://github.com/user-attachments/assets/2ee9c2f1-86ab-456d-bcfe-dd0b195b8f91" />

---

_End of Document_