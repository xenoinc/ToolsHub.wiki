Add-ins can create their own Preference page - _Options _ - extend the ``PreferencePage`` 

## Interface Parts


## Registering a Preference Page
The ``PreferencePageAddin`` extension node can be used to register any ``PreferencePageExtension`` abstract class. We have 2 methods for attaching to the preferences window, XML and Assembly code.

**XML Manifest**:
```xml
  <Extension path="/ToolsHub/PreferencePage">
    <PreferencePageAddin
      type="Xeno.ToolsHub.SampleXmlAddin.PreferenceHandler" />
  </Extension>
```
The following attribute(s) must be supplied when registering a preference page:
* **type**: class that implements the page (must be ``IPreferencePageExtension``).

**Assembly Code:**
```cs
using Xeno.ToolsHub.ExtensionModel;
using Xeno.ToolsHub.ExtensionModel.Preferences;

namespace Xeno.Test
{
  [Mono.Addins.Extension(
    NodeName = ExtensionName.PreferencePageAddin,
    Path = ExtensionPath.PreferencePage)]
  public class PreferenceHandler : PreferencePageExtension
  {
    // ...
  }
}
```

## Saving Settings
The ``PreferencePageExtension`` required you to 

In most cases, you'll probably maintain your saving inside of your view (_Windows Form_). Below is an example of that.

```cs
  // PerferenceHandler.cs
    public override void OnSave()
    {
      _page.OnSave();
    }

  // PreferencePage.cs
    public bool OnSave()
    {
      Log.Debug("Mock save, perform actions here.");
      return true;
    }
```