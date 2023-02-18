## Variables
### DS
**[DataStorage](https://github.com/ORF-4450/PitScouting/wiki/DataStorage)**

Placeholder

### key
**[string](https://docs.oracle.com/javase/7/docs/api/java/lang/String.html)**

Placeholder

### prefix
**[string](https://docs.oracle.com/javase/7/docs/api/java/lang/String.html)**

The text that goes before the value of the key

### suffix
**[string](https://docs.oracle.com/javase/7/docs/api/java/lang/String.html)**

The text that goes after the value of the key

### text
**[Text](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/UI.Text.html)**

Placeholder

## Functions
### Start()
**Start()**

If an error happens, such as DS or key being null, this script gets disabled

Sets text to the component returned by [GetComponent()](https://docs.unity3d.com/ScriptReference/GameObject.GetComponent.html)

### LateUpdate()
**LateUpdate()**

If text is not null, and data in DS contains the key, which is the string variable key in this script, the text of text gets set to the prefix + the value of the key from data in DS + the suffix.

Otherwise the text of text says that the key does not exist