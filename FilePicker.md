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

Sets tmp_file to a new FileInfo object for the path 
([Application.persistentDataPath](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html) +
[Path.DirectorySeparatorChar](https://learn.microsoft.com/en-us/dotnet/api/system.io.path.directoryseparatorchar?view=net-7.0) +
[dropdown.captionText](https://docs.unity3d.com/2018.3/Documentation/ScriptReference/UI.Dropdown-captionText.html).text)

If file is null and tmp_file exists, the contents file are set to the contents of tmp_file. The dataViewer text then gets set to the text in file.

If file is not null and does not exist, sets the first value of the dropdown to 0, refreshes whats shown, and then returns

If tmp_file is equal to file, it returns

File gets set to tmp_file

If file is a txt, dataViewer text gets set to the contents of file

If file is a png, the image display (DisplayedImage) gets enabled. It then checks if tmpFileName is not equal to getStringFromFile(tmp_file). If that returns as true then they create a new
[Texture2D](https://docs.unity3d.com/540/Documentation/ScriptReference/Texture2D.html)
called tex. Tex is loaded as getStringFromFile(tmp_file) using
[LoadImage](https://docs.unity3d.com/540/Documentation/ScriptReference/Texture2D.LoadImage.html)
([File.ReadAllBytes](https://docs.unity3d.com/ScriptReference/Windows.File.ReadAllBytes.html)(getStringFromFile(tmp_file)). 
After tex is loaded it then sets DisplayedImage to tex and then sets tmpFileName to the contents of tmp_file. Otherwise the file is not a png, and DisplayedImage is disabled

### Update()
**Update()**

If dropdown is null it returns

It creates a new List of the options in a Dropdown called files

It creates a [DirectoryInfo](https://learn.microsoft.com/en-us/dotnet/api/system.io.directoryinfo?view=net-7.0) of [Application.persistentDataPath[(https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html).

It adds a new option called "Choose a file" to files

For every single file in directory.[GetFiles()](https://learn.microsoft.com/en-us/dotnet/api/system.io.directory.getfiles?view=net-7.0) if the file name starts with "." or the extension is a ".json" it will add a new option called with the name of the file to files

Finally if the [options](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/UI.Dropdown-options.html) of dropdown is the equal to files, then all the options in dropdown get set to all the files.

### string getStringFromFile()
**getStringFromFile(FileInfo)**

If the argument file does not exist, it returns with the result "File not found"

Creates a
[StreamReader](https://learn.microsoft.com/en-us/dotnet/api/system.io.streamreader?view=net-7.0)
called sr that is equal to the text that was red from the argument file

Creates a new String called data that is equal to the return value from using
[getStringFromFile](https://learn.microsoft.com/en-us/dotnet/api/system.io.streamreader.readtoend?view=net-7.0)
on the argument file

It then
[closes sr](https://learn.microsoft.com/en-us/dotnet/api/system.io.streamreader.close?view=net-7.0#system-io-streamreader-close)
and returns the local data string

### loadFromSelectedFile()
**loadFromSelectedFile**

### clearFiles()
**clearFiles()**