# Ability Set

`RsAbilitySet` is a data set needed to initialize a character’s ability system.  
You can create an `RsAbilitySet` asset and use it by adding it to the `AbilitySets` variable in the character BP.  
The prefix for Ability assets is `ABS_`.  

It consists of a specific character’s initial abilities, effects, attributes, and tags.  
For descriptions of each component, please refer to the details below.  

<img alt="image" src="https://github.com/user-attachments/assets/15145f2f-8295-4223-951a-d7eb2cf5bc93" />

## Granted Abilities
A list of abilities that the character has from the start.
> ℹ️ For detailed information on Ability, refer to [**Ability Guide 🔗**](https://github.com/Woogl/ProjectRS/wiki/Ability-Guide)

## Granted Effects
A list of effects that are granted to the character from the start.
> ℹ️ For detailed information on Effect, refer to [**Effect Guide 🔗**](https://github.com/Woogl/ProjectRS/wiki/Effect-Guide)

## Granted Attributes
A list of the character’s initial attributes (stats).  
It can also be initialized using a data table composed of `RsAttributeTableRow`.
> ℹ️ For detailed information on Attribute, refer to [**Stat Guide 🔗**](https://github.com/Woogl/ProjectRS/wiki/Stat-Guide)

## Granted Tags
A list of tags that are granted to the character from the start.

---

# Character Ability System Initialization Process

## Player Character
The `RsPlayerCharacter` has a `PlayerState`, and the `AbilitySystemComponent` is located in the `PlayerState`.  
Since there is a character owned on the client side, the ASC is initialized at the `OnRep_PlayerState()` timing.

<img alt="image" src="https://github.com/user-attachments/assets/e4fa293c-020f-46b0-9ccb-c1d1dc7654a7" />

## Enemy Character
The `RsEnemyCharacter` doesn't have a `PlayerState`, and its `AbilitySystemComponent` is located in the character.  
Since all enemy characters are managed on the server side, the server initializes the ASC at the character's `BeginPlay()` timing.

<img alt="image" src="https://github.com/user-attachments/assets/e99d0aff-e55e-4056-80dc-2297594b12ea" />

---

_End of Document_