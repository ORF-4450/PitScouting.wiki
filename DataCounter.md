## Variables
### ds
**DataStorage**

Reference to Programmer-made script "DataStorage"
### prefix
**string**
### suffix
**string**
### text
**Text**

Reference to Unity-made script "Text"
### count
**int**


## Functions
### Start()
If ds is null it prints a warning log and disables the gameObject with the script

otherwise it sets text to the Text component on the gameObject holding this script
### FixedUpdate()
Every frame it calls addData in [DataStorage](https://github.com/ORF-4450/PitScouting/blob/30ff7a5c1f04d8b5e709cee13d8ea81be590a376/Assets/DataStorage.cs#L66) with

key: name of the gameObject this script is on

value: count converted to a string

overwrite: always true

DI: the object calling it

<br>

It also sets text to the prefix, count as a string, and suffix combined.
### changeData()
**changeData(object)**

It takes the object argument, converts it to a string, and parses it to an int. It then sets count to the int value.
### AdjustCount()
**AdjustCount(int)**

It takes the int argument and adds to it count
### clearData()
sets count to 0