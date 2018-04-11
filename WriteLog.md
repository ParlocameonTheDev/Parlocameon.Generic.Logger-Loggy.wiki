# Description
This is used by me to update log files, although I could start it this way. It takes a dirpath and filename like the WriteLog, overridden the same way.
***
Example Path: C:\Users\user\appdatamysoftware\
WHAT NOT TO DO: 
* C:\Users\user\appdatamysoftware
*Don't leave an open path, especially if using autocomplete!!!*
***
# Example
Finally, an example of it being used.
```CSHARP
//params
WriteLog(String dirpath, String filename, String message, Headers h);
```
```CSHARP
String appDataLocalPath = Logspace.appDataLocalPath;
String dirpath = appDataLocalPath + @"\myprogram\";

//WAYS TO USE
String path = WriteLog(dirpath, "my.log", "this is my message", Headers.INFO);
//OUTPUT: my.log -> [INFO]: this is my message
String path = WriteLog(dirpath+@"my.log", null, ip + "CONNECTED", Headers.STATUS);
//OUTPUT: my.log -> [STATUS]: xx.xxx.xxx.xxxx CONNECTED
```


