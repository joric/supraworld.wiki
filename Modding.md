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

## References

* https://www.unknowncheats.me/forum/cheat-engine-tables/713909-supraworld.html Supraworld Cheat Engine table
* https://fearlessrevolution.com/viewtopic.php?f=4&t=36405 Supraworld Cheat Engine table (flight mode)
* https://opm.fransbouma.com/uuuv5.htm Universal Unreal Engine 5 Unlocker (has free camera but teleport doesn't work)
* https://github.com/UE4SS-RE/RE-UE4SS/pull/972 Added UE4SS support for UE 5.6 (2025-08-22)
* https://github.com/UE4SS-RE/RE-UE4SS/issues/514 toggledebugcamera not "untoggling"
* https://discord.gg/TBu8mh2UHA ([Making a BP mod discussion](https://discord.com/channels/1148976194050605066/1148978383867351050/1408684105704542270)) UE4SS Discord
* https://github.com/Lpsd/FastTravelAnywhere FastTravelAnywhere Mod for Stalker 2
* https://pwmodding.wiki/docs/category/lua-modding Palworld modding wiki
* https://modding.wiki/en/hogwartslegacy/developers/luaexamples Hogwarts Legacy modding examples


