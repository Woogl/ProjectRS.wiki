# Definition
A data table for managing the data used by effects.  
It is designed by designers and implemented by programmers.

***

# Development Principle

For each effect, how the table data is used is specified by the designer, and the programmer implements it exactly as specified.

> ⚠️ We abandon standardization and reuse for effect except damage.  
> This is because standardizing and reusing effect causes the following issues:
> * It requires designers to have implementation knowledge.
> * It reduces designers’ freedom to game design.

## Responsibilities of Designer

Whenever designing a new character or skill, designer must specify in the document all table parameter for every effect to be used.

## Responsibilities of Programmers

Based on the document, programmers add new GE asset and implement it.  
They also support designers so that they can use the table data exactly as described in the document.

---

# Effect Table Columns

<img alt="image" src="https://github.com/user-attachments/assets/754253db-7c29-487a-b784-68e0264bffd6" />

* **Row Name**: Primary key (FName)
* **Effect Class**: Gameplay Effect asset path (FString)
* **Key1**: Parameter key used by designers (FName)
* **Value1**: Parameter value used by designers (FString)  
......
* **Key9**: Parameter key used by designers (FName)
* **Value9**: Parameter value used by designers (FString) 
* **Duration**: Duration of the effect
* **Effect Name**: UI display name
* **Description**: UI display description
---

# How to Use Effect Table in Gameplay

## Used in abilities
Open the ability asset and enter the data table and RowName you want to use.

<img alt="image" src="https://github.com/user-attachments/assets/0bad4ba0-2dd1-4ccd-8342-4b384a2ac5ee" />

* **Effect Tables**: Enter the effect data tables to use. The damage data table can also be used.
* **Effect Map Data Table**: Select the RowName of the effect to use from the data table.
* **Effect Map**: Used when you want to select an custom `RsGameplayEffect` directly without using the effect table.  

> ℹ️ For more details on `RsGameplayEffect`, refer to [**Effect Guide 🔗**](https://github.com/Woogl/ProjectRS/wiki/Effect-Guide)

## Blueprint Function

In Blueprints, you can apply effects using a data table.

<img alt="image" src="https://github.com/user-attachments/assets/e27aa8fa-76c9-4512-8254-192fb278276d" />

---

# Effect Development Guide for Programmer

_Writting…_

***

_End of Document_