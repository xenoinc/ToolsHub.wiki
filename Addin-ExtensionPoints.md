This project heavily relies on Mono.Addins to extend the system.

# List of ExtensionPoints

| ExtensionPoint | Status | Description |
|---|---|---|
| ``/ToolsHub/OnStartup`` | _active_ | Called when application is starting up but not yet fully initialized. |
| ``/ToolsHub/Utility`` | _inactive_ | After system is loaded, execute add-on utility or service |


## OnStartup

The ``OnStartup`` ExtensionPoint and ``OnStartupAddin`` ExtensionNode are defined by ``ToolsHub.addin.xml`` inside of the main project.

Defining the Extension Point:
```xml
  <ExtensionPoint Path="/ToolsHub/OnStartup">
    <ExtensionNode Name="OnStartupAddin" ObjectType="Xeno.ToolsHub.ExtensionModel.ApplicationAddin" />
  </ExtensionPoint>
```

Calling your add-in:
```xml
  <Extension path="/ToolsHub/OnStartup">
    <OnStartupAddin type="Xeno.ToolsHub.LocalAddins.StartupAddins.SampleStartupAddin" />
  </Extension>
```