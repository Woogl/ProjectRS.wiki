# Definition

An entity that can be controlled by a player or AI.  
It is capable of engaging in combat.

* **Examples**  
Player Character, Enemy Character

***

# Creation Guide 
Create an blueprint class by inheriting from `RsPlayerCharacter` for player, or `RsEnemyCharacter` for enemy.

* **Mesh**: Skeletal mesh that is visualized.
* **Team Id**: It used to determine ally/enemy relationships and for targeting filters.
  * `ERsTeamId::Player`
  * `ERsTeamId::Enemy`
  * `ERsTeamId::Neutral`
* **Ability Sets**: Data sets that need to initialize ability system.  
* **Portrait**: Character's portrait displayed in UI.
* **CharacterName**: Character's name displayed in UI.
* **Description**: Character's description displayed in UI.
****

***

# Ability Set

`RsAbilitySet` is a data set needed to initialize a character’s ability system.  
You can create an `RsAbilitySet` asset and use it by adding it to the `AbilitySets` variable in the character BP.  
The prefix for AbilitySet is `ABS_`.  

It consists of a specific character’s initial abilities, effects, attributes, and tags.  
For descriptions of each component, please refer to the details below.  

<img alt="image" src="https://github.com/user-attachments/assets/15145f2f-8295-4223-951a-d7eb2cf5bc93" />

## Granted Abilities
A list of abilities that the character has from the start.
> ℹ️ For detailed information on Ability, refer to [**Ability Guide 🔗**](https://github.com/Woogl/ProjectRS/wiki/Ability-Guide)

## Granted Effects
A list of effects that apply to the character from the start.
> ℹ️ For detailed information on Effect, refer to [**Effect Guide 🔗**](https://github.com/Woogl/ProjectRS/wiki/Effect-Guide)

## Granted Attributes
A list of the character’s initial attributes (stats).  
It can also be initialized by a data table row using `RsAttributeTableRow`.
> ℹ️ For detailed information on Attribute, refer to [**Stat Guide 🔗**](https://github.com/Woogl/ProjectRS/wiki/Stat-Guide)

## Granted Tags
A list of tags that are added to the character from the start.

---

# Ability System Initialization Process

In our game, the `RsAbilitySystemComponent` is located on the `RsCharacterBase`. Therefore, the ASC's owner and avatar actor is the character.  
This is because each party member character is an independent combat entity, and resurrection or respawn during combat rarely occurs in this game.  
The `RsPlayerState` will be focused on managing user account-related information (user ID, account level, access time).

## Player Character
The `RsPlayerCharacter`’s ASC is initialized on the server during `PossessedBy()`.  
Because some characters are client-owned, the ASC is also initialized on the client when `OnRep_Controller()` is called.

<img alt="image" src="https://github.com/user-attachments/assets/efc91d4e-9530-42c0-b6d8-1f1ef1299dc7" />

<!--
@startuml RsPlayerCharacter ASC Initialization
alt Server-side
ARsPlayerCharacter -> ARsPlayerCharacter : PossessedBy()
ARsPlayerCharacter -> URsAbilitySystemComponent : InitAbilityActorInfo()

else Client-side
ARsPlayerCharacter -> ARsPlayerCharacter : OnRep_Controller()
ARsPlayerCharacter -> URsAbilitySystemComponent : InitAbilityActorInfo()

end

URsAbilitySystemComponent -> URsAbilitySystemComponent : InitAbilitySet()
note left
    Grant Abilities / Effects / Attributes / Tags 
end note
@enduml
-->

## Enemy Character
Because all `RsEnemyCharacter`s are server-owned, their ASCs are initialized on the server during `BeginPlay()`.

<img alt="image" src="https://github.com/user-attachments/assets/c1c90bea-bbe4-4cf3-86c0-f42c35109af4" />

<!--
@startuml RsEnemyCharacter Initialization
ARsEnemyCharacter -> ARsEnemyCharacter : BeginPlay()
ARsEnemyCharacter -> URsAbilitySystemComponent : InitAbilityActorInfo()
URsAbilitySystemComponent -> URsAbilitySystemComponent : InitAbilitySet()
note left
    Grant Abilities / Effects / Attributes / Tags 
end note
@enduml
-->

---

_End of Document_