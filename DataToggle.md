### ds
**DataStorage**

A reference to the Programmer-made script "DataStorage"
### toggle
**Toggle**

A reference to the Unity-made script "Toggle"
### UncheckedResponse
**string**

The output string when Toggle is false
### CheckedResponse
**string**

The output string when Toggle is true

## Functions
### Start()
**toggle**

Sets toggle to the Toggle component on the gameObject
### changeData()
**changeData(object)**

[DataInputField](https://github.com/ORF-4450/PitScouting/wiki/DataInputField)

DataInputField calls it, unsure at this moment how it works. 

**if change is converted to string and equals changeBool (which is always false)**

The end result is either turning toggle on or off dependent on the object argument

**if it either does not equal false or the variables don't work in the if**

It prints out a warning. 


Will remove soon but why don't we do 
Debug.LogWarning($"Problem changing data for {this.gameObject.name} passed object {change.ToString()} instead of a boolean.");
instead of
Debug.LogWarning("Problem changinmg data for " + this.gameObject.name + " passed object " + change.ToString() + " instead of a boolean.");

Also theres a typo, you have changinmg instead of changing

### clearData()

Turns off the toggle, regardless of state
### Update()
Every frame it calls addData in 
[DataStorage](https://github.com/ORF-4450/PitScouting/blob/30ff7a5c1f04d8b5e709cee13d8ea81be590a376/Assets/DataStorage.cs#L66) 
with key: name of the object, value: checked or unchecked response based on toggle, overwrite: always true, and DI: the object calling it