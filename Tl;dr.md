# nucs.JsonSettings
After coping with dozen of over-complicated settings solutions I've decided to write my own to keep it as simple as possible.
Two classes, one for plain text settings and the other for encrypted settings file

## Tl;dr
### JsonSettings (Plain text settings)
JsonSettings is the abstract-most class that also inherits ISavable.
Here is a self explanatory example to how and what:

```C#
class MySettings : JsonSettings {
    //This is used for default saving and loading so you won't have to specify the filename/path every time.
    //Putting just a filename without folder will put it inside the executing file's directory.
    public override string FileName { get; set; } = "TheDefaultFilename.extension"; //for loading and saving.

    #region Settings

    public string SomeProperty { get; set; }
    public int SomeNumberWithDefaultValue { get; set; } = 1;

    #endregion

    public MySettings() { }
    public MySettings(string fileName) : base(fileName) { }
}
```

Then you can load it anywhere and save any time.<br>
Note: changing properties does not write to file unless you call `Save()`.
```C#
var settings = JsonSettings.Load<MySettings>(); //Load from FileName value in a newly constructed MySettings.
var settings = JsonSettings.Load<MySettings>("C:/folder/somefile.extension"); //Load from specific location.
settings.SomeProperty = "somevalue";
settings.Save();
```

### EncryptedJsonSettings (Encrypted settings file)
Encrypted settings uses [Rijndael256](https://github.com/2Toad/Rijndael256) for a cross-platform cryptography.<br>
The encryption/decryption configuration are: KeySize.Aes256, rest is default.<br>

Encrypted settings writing approach is not different from `JsonSettings`.<br>
The only major difference is that you'll need to pass a password/key during loading/construction.

```C#
class MyEncryptedSettings : EncryptedJsonSettings {
    //This is used for default saving and loading so you won't have to specify the filename/path every time.
    //Putting just a filename without folder will put it inside the executing file's directory.
    public override string FileName { get; set; } = "TheDefaultFilename"; //for loading and saving.

    #region Settings

    public string SomeProperty { get; set; }
    public int SomeNumberWithDefaultValue { get; set; } = 1;

    #endregion

    public MyEncryptedSettings() { }
    public MyEncryptedSettings(string password) : base(password) { }
    public MyEncryptedSettings(string password, string fileName = "##DEFAULT##") : base(password, fileName) { }
    public MyEncryptedSettings(SecureString password) : base(password) { }
    public MyEncryptedSettings(SecureString password, string fileName = "##DEFAULT##") : base(password, fileName) { }
}
```
And the execution is quite similar too, just `EncryptedJsonSettings` is used instead of `JsonSettings`.
```C#
var settings = EncryptedJsonSettings.Load<MyEncryptedSettings>("MySafePassword"); //Load from FileName value in a newly constructed MySettings.
var settings = EncryptedJsonSettings.Load<MyEncryptedSettings>("MySafePassword","C:/folder/somefile.extension"); //Load from specific location.
//Note: SecureString can be also used.
settings.SomeProperty = "somevalue";
settings.Save();
```

### Bags - Easiest so far
To even make it much easier, `SettingsBag` and `EncryptedSettingsBag` were invented.
Add, delete, change properties on the fly as you develop.
```C#
var settings = EncryptedJsonSettings.Load<EncryptedSettingsBag>("password").EnableAutosave();
var settings = JsonSettings.Load<SettingsBag>().EnableAutosave();
settings["key"] = 123; //Already saved to file.
if ((int?)settings["key"]!=123)
    //do something
```