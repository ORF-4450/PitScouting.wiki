# Data Storage Location
Data is stored in [this google sheet](https://docs.google.com/spreadsheets/d/1N1i6EP5j33vsVGDgUi5um9xAgpaEEznFEuHEcu2gV5E/edit#gid=1103749201), and [this google sheet](https://docs.google.com/spreadsheets/d/1De3G0N53tk8LeQx9lYFPNxRv6NTjTdZt8M8NXmXs2jE/edit#gid=1103749201).

# DataStore
DataStore is a script that is designed to store, receive, and send data. It interprets data, stores it away as .txt's, and reads that to send.

DataStorage is essentially a library for the rest of the app.

## Variables
### data
Dictionary<string, string>
### inputs
Dictionary<string, DataInput>
### ServerBaseURL
string
### Version
string[]
### GoogleForm
GoogleForm
### DataStorageKey
string
### appName
string 
### CurrentDownloadRequest
UnityWebRequest 
### CurrentUploadRequest
UnityWebRequest 
### uploadResultText
ResultText 
### downloadResultText
ResultText

## Functions
### Start()
### LateUpdate()
### addData()
addData(string, string, bool)

addData(string, string, bool, DataInput)
### saveToFile()
saveToFile(bool)
### saveAndClear()
### isStaticKey()
isStaticKey(string)
### sync()
### syncRoutine()
### pingTest()
### downloadJson()
### uploadData()
### GetRequest()
GetRequest(string, Action<UnityWebRequest>)

# [DataStoreEditor](https://github.com/ORF-4450/PitScouting/wiki/DataStoreEditor)
DataStoreEditor is a script that controls the inspector menu (Editor in Unity). It creates buttons to trigger functions and text boxes for text inputs.