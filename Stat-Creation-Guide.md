# Definition

Stat is an attribute owned by a character.  
It can increase or decrease through buffs/debuffs, resource consumption, or growth.

---

## Register Stat

> ⚠️ New `GameplayAttribute` classes can only be added via C++ code. Please contact a programmer.

Mappings between stat tags and attribute is required.  

<img width="857" height="930" alt="image" src="https://github.com/user-attachments/assets/141c1828-dc88-4a97-907a-c5bdc4cf9684" />

Stat tags are used during the initialization process of `RsAbilitySystemComponent`.  
Coefficient tags are used in coefficient expressions within effects.

---

## Coefficient expression guide

We support simple formula-style scripts to manage various expressions that reference stats.
These are especially useful in the effect table.

### Supported Coefficient Stats
The tags and attributes registered in Coefficients above can be used in scripts.

### Rules
1. Basic arithmetic operators are supported. `+-*/`
2. Round brackets parentheses are supported. `()`
3. `Coefficient.@@@.Source` refers to the caster’s @@@ stat, and `Coefficient.@@@.Target` refers to the target’s @@@ stat.

### Examples
> `(Coefficient.ATK.Source * 0.8) + 150`  
> The value obtained by multiplying the caster’s ATK stat by 0.8 and adding a constant value of 150.  

> `(Coefficient.HPmax.Target - Coefficient.HPcur.Target * 0.9)`  
> The value obtained by taking the target’s lost HP and multiplying it by 0.1.  