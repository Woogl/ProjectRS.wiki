# Definition
Effect table is a data table for managing the data used by effects.  
It is designed by planners and implemented by programmers.

***

# Development Principle

For each effect type, how the table data is used is designed by the planner, and the programmer implements it exactly as specified.

> ⚠️ We abandon standardization and reuse for effect types except damage.  
> This is because standardizing and reusing effect types causes the following issues:
> * It requires designers to have implementation-level knowledge.
> * As a result, it reduces designers’ freedom to design tables.

## Responsibilities of Designer

Whenever designing a new character or skill, designer must specify in the document all table parameter for every effect to be used.

## Responsibilities of Programmers

Based on the document, programmers add new GE asset and implement it.  
They also support designers so that they can use the table data exactly as described in the document.

---

# Effect Table Columns

* **RowName**: Primary key (FName)
* **EffectClass**: Gameplay Effect asset path (FString)
* **Key1**: Parameter key used by designers (FName)
* **Value1**: Parameter value used by designers (FString)
...
* **Key9**: (omitted)
* **Value9**: (omitted)
* **Duration**: Duration of the effect.
* **EffectName**: UI display name
* **Description**: UI display description
---

# How to Use Effects in Abilities

Open the ability asset and enter the data table and RowName you want to use.

* **Effect Map**: Used when you want to select an effect class directly without using the effect table.
* **Effect Tables**: Enter the effect data tables to use.
* **Effect Map Data Table**: Select the RowName of the effect to use from the data table.