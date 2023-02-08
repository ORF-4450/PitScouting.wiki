## Variables

### DS
**DataStorage**

DataStorage script to pull data from.

### MainMenu
**GameObject**

### ScoutingMenu
**GameObject**

### FileMenu
**GameObject**

### dropdown
**Dropdown**

### dataViewer
**Text**

### file
**FileInfo**

### resultText
**Text**

### Displayed Image
**RawImage**

## Functions

### loadMenu()
**loadMenu()**

Enables the Main, Scouting, and File menu game object's in hierarchy with [SetActive](https://docs.unity3d.com/ScriptReference/GameObject.SetActive.html)

### Start()
**Start()**

Sets DS to an instance of DataStorage (not entirely sure what instance as it doesn't use GameObject.GetComponent<>();

### LateUpdate()
**LateUpdate**

If dropdown doesnt exist, only has 1 option, or the last option is ".DS_Store" it returns

Sets tmp_file to a new FileInfo object for the path ([Application.persistentDataPath[(https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) + [Path.DirectorySeparatorChar](https://learn.microsoft.com/en-us/dotnet/api/system.io.path.directoryseparatorchar?view=net-7.0) + [dropdown.captionText](https://docs.unity3d.com/2018.3/Documentation/ScriptReference/UI.Dropdown-captionText.html).text)

If file is null and tmp_file exists, the contents file are set to the contents of tmp_file. The dataViewer text then gets set to the text in file.

If file is not null and does not exist, sets the first value of the dropdown to 0, refreshes whats shown, and then returns

If tmp_file is equal to file, it returns

File gets set to tmp_file

If file is a txt, dataViewer text gets set to the contents of file

If file is a png, the image display (DisplayedImage) gets enabled. 
It then checks if tmpFileName is not equal to ([Application.persistentDataPath[(https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) + [Path.DirectorySeparatorChar](https://learn.microsoft.com/en-us/dotnet/api/system.io.path.directoryseparatorchar?view=net-7.0) + [dropdown.captionText](https://docs.unity3d.com/2018.3/Documentation/ScriptReference/UI.Dropdown-captionText.html).text). 
If that returns as true then they create a new [Texture2D](https://docs.unity3d.com/540/Documentation/ScriptReference/Texture2D.html) called tex. 
Tex is loaded as ([Application.persistentDataPath[(https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) + [Path.DirectorySeparatorChar](https://learn.microsoft.com/en-us/dotnet/api/system.io.path.directoryseparatorchar?view=net-7.0) + [dropdown.captionText](https://docs.unity3d.com/2018.3/Documentation/ScriptReference/UI.Dropdown-captionText.html).text) using 
[LoadImage](https://docs.unity3d.com/540/Documentation/ScriptReference/Texture2D.LoadImage.html)
([File.ReadAllBytes](https://docs.unity3d.com/ScriptReference/Windows.File.ReadAllBytes.html)(input here)). 
After tex is loaded it then sets DisplayedImage to tex and then sets tmpFileName to ([Application.persistentDataPath[(https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) + [Path.DirectorySeparatorChar](https://learn.microsoft.com/en-us/dotnet/api/system.io.path.directoryseparatorchar?view=net-7.0) + [dropdown.captionText](https://docs.unity3d.com/2018.3/Documentation/ScriptReference/UI.Dropdown-captionText.html).text).

If the file is not a png, DisplayedImage is disabled

### Update()
**Update()**

If dropdown is null it returns

It creates a new List of the options in a Dropdown called files

It creates a [DirectoryInfo](https://learn.microsoft.com/en-us/dotnet/api/system.io.directoryinfo?view=net-7.0) of [Application.persistentDataPath[(https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html).

It adds a new option called "Choose a file" to files

For every single file in directory.[GetFiles()](https://learn.microsoft.com/en-us/dotnet/api/system.io.directory.getfiles?view=net-7.0) if the file name starts with "." or the extension is a ".json" it will add a new option called with the name of the file to files

Finally if the [options](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/UI.Dropdown-options.html) of dropdown is the equal to files, then all the options in dropdown get set to all the files.

### getStringFromFile()
**getStringFromFile(FileInfo)**

### loadFromSelectedFile()
**loadFromSelectedFile**

### clearFiles()
**clearFiles()**