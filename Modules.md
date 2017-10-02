# Modules
Modules were made to make your life easier.<br>
A reasonably good API is available to intercept almost every stage during loading and saving of a file.<br>
<br>
The most basic example I can show is a module that saves the file as base64 instead of readable string (see [this](https://github.com/Nucs/JsonSettings/blob/master/src/Modulation/Base64Module.cs)).

## Available Modules
* [RijndaelModule](https://github.com/Nucs/JsonSettings/blob/master/src/Modulation/RijndaelModule.cs) (extension: `.WithEncryption(string/SecureString)`) - see ref below.
* [Base64Module](https://github.com/Nucs/JsonSettings/blob/master/src/Modulation/Base64Module.cs) (extension: `.WithBase64()`)

## Execution Order
The events are many to allow as much interception as possible.<br>
The event handler do not return any data but instead they pass the reference to the object that will be used in the next stage therefore anything that is passed with ref can be modified.<br>
**Loading**
```C#
event BeforeLoadHandler BeforeLoad(ref string source); //source is the file that will be loaded.
event DecryptHandler Decrypt(ref byte[] data);
event AfterDecryptHandler AfterDecrypt(ref byte[] data);
event BeforeDeserializeHandler BeforeDeserialize(ref string data);
event AfterDeserializeHandler AfterDeserialize();
event AfterLoadHandler AfterLoad();
```

**Saving**
```C#
event BeforeSaveHandler BeforeSave(ref string destinition);
event BeforeSerializeHandler BeforeSerialize();
event AfterSerializeHandler AfterSerialize(ref string data);
event EncryptHandler Encrypt(ref byte[] data);
event AfterEncryptHandler AfterEncrypt(ref byte[] data);
event AfterSaveHandler AfterSave(string destinition);
```
## Cryptography / Encoding Decoding
When attaching to `OnEncrypt` event, it'll push to the end of the event queue - meaning it will receive the data after all the events/modules that were attached to it before.<br>
When attaching to `OnDecrypt`, it is pushed to the beginning of the event queue.<br>
Hence encryption/encoding and decryption/decoding is automatically in the right order.<br>

## RijndaelModule
The module uses modified version of [Rijndael256](https://github.com/2Toad/Rijndael256) for a cross-platform cryptography.<br>
The encryption/decryption configuration are: KeySize.Aes256, rest is default.<br>
