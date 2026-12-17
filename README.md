# CommonUser

Platform user initialization and online session support for Unreal Engine.

## Integration

Follow AsyncAction_CommonUserInitialize for sign-in and CommonSessionSubsystem for session operations. Configure an online provider for the target platform.

## Installation

For a working example, clone [LyraFrameworkPublic](https://github.com/MIbnuSyaBan/LyraFrameworkPublic) with its submodules. To integrate this plugin separately, place the repository in `Plugins/CommonUser`, enable `CommonUser` in your project and rebuild the editor target with Unreal Engine 5.9.

**Plugin dependencies declared in [CommonUser.uplugin](CommonUser.uplugin)**

OnlineSubsystem, OnlineSubsystemUtils, OnlineServices

## Credits

Original plugin by Epic Games, Inc. See the [Lyra Starter Game](https://dev.epicgames.com/documentation/en-us/unreal-engine/lyra-sample-game-in-unreal-engine) for the reference implementation. This repository contains the version maintained for [LyraFrameworkPublic](https://github.com/MIbnuSyaBan/LyraFrameworkPublic). The framework builds on Epic Games' [Lyra Starter Game](https://dev.epicgames.com/documentation/en-us/unreal-engine/lyra-sample-game-in-unreal-engine) and integrates modular plugins by [Chronicler Software](https://github.com/chronicler-software).

Existing copyright and license notices apply to their respective files.
