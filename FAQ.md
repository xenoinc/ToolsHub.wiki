
# Mono.Addins
More information can be found on the (Mono.Addins' wiki page)[https://github.com/mono/mono-addins/wiki].


## Why isn't my add-in discovered?
Using the ``mautil` (_Mono.Addin Util_) we can see what it's checking for and attempting to load.

Running the following diagnostic command should assist.

```
mautil -reg <path-to-registry> -p <path-to-application> reg-build -v
```

Output should resemble something like this:
```
Checking: C:\dev\ToolsHub\output
Folders checked (30 ms)
Looking for addins
Checking: C:\dev\ToolsHub\output
Scanning file: C:\dev\ToolsHub\output\mautil.exe
Using assembly reflector: Mono.Addins.Database.DefaultAssemblyReflector
Scanning file: C:\dev\ToolsHub\output\Mono.Addins.dll
Scanning file: C:\dev\ToolsHub\output\Mono.Addins.Setup.dll
Scanning file: C:\dev\ToolsHub\output\Newtonsoft.Json.dll
Scanning file: C:\dev\ToolsHub\output\ToolsHub.exe
Scanning file: C:\dev\ToolsHub\output\VeraCryptAddin.dll
Folders scan completed (275 ms)
Regenerating all add-in relations.
Generating add-in extension maps
WARNING: The add-in 'ToolsHub,1.0' is trying to extend '', but there isn't any add-in defining this extension point
Addin relation map generated.
  Addins Updated: 2
  Extension points: 3
  Extensions: 1
  Extension nodes: 3
  Node sets: 0
Add-in relations analyzed (50 ms)
```
