# Labi Cast Receiver

[简体中文](README.zh-CN.md)

Labi Cast Receiver turns a TV into a destination for screen mirroring and media playback. This repository is the home of the Android TV and HarmonyOS receiver apps.

## Release status

**Documentation preview.** The app source and binary dependencies are under review. There is no buildable checkout, SDK download or installable package in this repository yet.

## How the apps fit together

| Platform | Application | SDK dependency | App package |
| --- | --- | --- | --- |
| Android TV | Android UI and platform integration | Maven AARs | APK |
| HarmonyOS | ArkUI and platform integration | Bytecode HARs | HAP |

The planned source release covers the home screen, settings, permission prompts, receiver controls and SDK integration. Discovery, casting protocols, media processing and the file transfer engine stay in the closed-source Labi Cast SDK. Supported features will be listed by platform and SDK version when verified.

## Building and contributing

The first source release will include build instructions, dependency versions, checksums and licensing terms. Official signing keys and service credentials stay private. Local test builds use separate application IDs so they can coexist with the official app.

[Open an issue](https://github.com/shenyingjun5/Labi-Cast-Receiver/issues) to suggest a feature or describe a compatibility problem. Include the device model, OS version, sender app and steps to reproduce. Remove personal information, pairing codes and credentials from logs and screenshots.
