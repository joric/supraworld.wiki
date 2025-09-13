This article is about altering the game with UE4SS and (possibly) Cheat Engine.

* **New!** Supraworld Mods by @w1zml (noclip with in-game controls): https://github.com/w1zlm/supraworld-mods

## UE4SS

Download UE4SS experimental release ([#972](https://github.com/UE4SS-RE/RE-UE4SS/pull/972)) here (I use zDEV version): https://github.com/UE4SS-RE/RE-UE4SS/releases/

Put `ue4ss` folder and `dwmapi.dll` next to `Supraworld-Win64-Shipping.exe`. Copy the entire [Supraworld](https://github.com/joric/supraworld/blob/main/scripts/ue4ss/Mods/) directory to `ue4ss/Mods` (the main script should be `ue4ss/Mods/Supraworld/main.lua`). UE 5.6+ needs editing `UE4SS-settings.ini`:

```ini
[EngineVersionOverride]
MajorVersion = 5
MinorVersion = 6
```

### SupraTools

Moved to https://github.com/joric/SupraTools/wiki
