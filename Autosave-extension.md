`nucs.JsonSettings.Autosave` is an package that provides an extension to `JsonSettings` that allows you to wrap a class via transparent proxy to autosave everytime a property/setting change.

```C#
Settings x  = JsonSettings.Load<Settings>().EnableAutosave();
//or with an interface
ISettings x = JsonSettings.Load<Settings>().EnableIAutosave<ISettings>(); //Settings implements interface ISettings

x.Property = "value"; //saved.
```
Requirements:
* All properties must be `virtual`, if a property is not virtual then it'll not set `Save`.
* Settings class mustn't be a nested class (Castle.Core requirement).
* Call `EnableAutosave/EnableIAutosave` after loading/creating the settings.