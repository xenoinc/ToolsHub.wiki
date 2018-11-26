This project heavily relies on Mono.Addins to extend the system.

## List of ExtensionPoints

| ExtensionPoint | Status | Description |
|---|---|---|
| ``/ToolsHub/OnStartup`` | _active_ | Called when application is starting up but not yet fully initialized. |
| ``/ToolsHub/Utility`` | _inactive_ | After system is loaded, execute add-on utility or service |
