In this example, we'll focus on defining our add-in via assembly versus an XML-manifest.

We'll be taking apart a basic Pomodoro Timer project extends the [[SystemTray]] and [[PropertiesPage]] extension points.

## Getting Started
1. Check-out the ToolsHub project and compile the code
2. In the ``Addons`` folder, create a new ``Class Library (.NET Framework)``. Here we'll be naming ours ``PomodoroAddin``.
3. Set the Build's ``Output Path`` to the same as ToolsHub's (``..\..\..\output\``)
    * Since our project is immature, you don't get a fancy SDK yet

## Defining your Add-in
Let's start by creating a class called, ``AddinAssembly.cs``

```cs
// Define our add-in
[assembly: Mono.Addins.Addin(
  Namespace = "",
  Id = "PomodoroAddin",
  Category = "Tools",
  CompatVersion = "0.3",
  EnabledByDefault = true,
  Version = "0.3",
  Flags = Mono.Addins.Description.AddinFlags.None,
  Url = "https://github.com/xenoinc/ToolsHub")]

// Attach to add-in host
[assembly: Mono.Addins.AddinDependency("XenoInnovations.ToolsHub", "0.3")]
```

### Mono.Addins.Addin
You only need to modify:
* ``Id``
* ``Version``
* ``EnabledByDefault``

Optional arguments:
* ``Flags``
* ``Url``

Required:
* ``CompatVersion`` - Current version is, ``0.3``

### Mono.Addins.AddinDependency
The only time you'll modify this is if the base version of ToolsHub changes and your add-in needs to support a higher framework version.  Currently, we're using ``0.3``

## SystemTray ExtensionPoint
