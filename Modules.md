# Modules
Modules were made to make your life easier.<br>
A reasonably good API is available to intercept almost every stage during loading and saving of a file.<br>
<br>
The most basic example I can show is a module that saves the file as base64 instead of readable string (see [this](https://github.com/Nucs/JsonSettings/blob/master/src/Modulation/Base64Module.cs)).

## Available Modules
* [RijndaelModule](https://github.com/Nucs/JsonSettings/blob/master/src/Modulation/RijndaelModule.cs) (extension: `.WithEncryption(string/SecureString)`) - see ref below.
* [Base64Module](https://github.com/Nucs/JsonSettings/blob/master/src/Modulation/Base64Module.cs) (extension: `.WithBase64()`)

## Execution Order


## Cryptography / Encoding Decoding
When attaching to `OnEncrypt` event, it'll push to the end of the event queue - meaning it will receive the data after all the events/modules that were attached to it before.<br>
When attaching to `OnDecrypt`, it is pushed to the beginning of the event queue.<br>
Hence encryption/encoding and decryption/decoding is automatically in the right order.<br>

## RijndaelModule
The module uses modified version of [Rijndael256](https://github.com/2Toad/Rijndael256) for a cross-platform cryptography.<br>
The encryption/decryption configuration are: KeySize.Aes256, rest is default.<br>
