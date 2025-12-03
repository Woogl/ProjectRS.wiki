# Definition

A kind of Effect that can reduce health, and stagger stats.  
* **Examples**  
Melee attack damage, Bullet damage

---

# Damage Pipeline
<img alt="image" src="https://github.com/user-attachments/assets/ccdd12dc-c3b7-461c-ae2c-f4beffe8b764" />

## Damage Application Rules
Damage effects and damage-blocking effects are governed by the “Pierce” and “Tier” rules.  
Higher numbers indicate stronger effects.

* **Tier** : The priority used to block damage, or to break through damage blocking.
* **Pierce** : Can penetrate damage-blocking effects of the same or lower Tier.

> ℹ️ Example  
> * A character with `INV Tier 1` can block damage with `INV Pierce 0`  
> * A Damage with `SUA Pierce 1` can trigger a hit reaction in a character with `SUA Tier 1`.

## Damage Formula
> Final Damage = Base Damage * Critical Multiplier * Reduction Multiplier * Groggy Multiplier  
> * Base Damage = Σ(Each stat * Each coefficient)  
> * Critical Multiplier = if critical hit, (1 + Source’s CRTdmg * 0.01), otherwise 1  
> * Reduction Multiplier = 190 / (190 + Target’s DEF)  
> * Groggy Multiplier = if target is groggy, 1.6, otherwise 1

---

# Creation Guide
## Using Effect Asset
You can create damage effect asset with the `RsDamageEffectComponent`.  
See [**Effect Guide 🔗**](https://github.com/Woogl/ProjectRS/wiki/Effect-Guide#damage).

## Using Damage Table
You can edit damage values using the `RsDamageTableRow` data table.  
It’s easy to bulk-edit and manage data.
<img alt="image" src="https://github.com/user-attachments/assets/1f44e30a-144d-4b77-b364-342d4cc05509" />

> ℹ️ `RsDamageTableRow` uses the `GE_Damage` asset to apply all damage.

