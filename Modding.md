## UE4SS

Download UE4SS UE5.6 release ([#972](https://github.com/UE4SS-RE/RE-UE4SS/pull/972)) here: https://github.com/UE4SS-RE/RE-UE4SS/releases/

I use [zDEV-UE4SS_v3.0.1-462-gd62187b.zip](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/experimental-latest/zDEV-UE4SS_v3.0.1-464-gc343a32.zip), it has a separate console, you just press `Restart All Mods` after editing the files.

Sadly, `ghost`, `fly` and other built-in UE cheats don't work. You can try `toggledebugcamera` but it's doesn't untoggle ([#514](https://github.com/UE4SS-RE/RE-UE4SS/issues/514)).

Put `ue4ss` folder and `dwmapi.dll` next to `Supraworld-Win64-Shipping.exe`. Copy [main.lua](https://github.com/joric/supraworld/blob/main/scripts/ue4ss/Mods/Supraworld/Scripts/main.lua) to `ue4ss/Mods/Supraworld/Scripts` and enable `Supraworld` in mods config. Use C to toggle noclip, mouse wheel to change speed, mouse click to teleport.

<details>

<summary>This is how sandbox looks without blocking volumes - it's playable, but rather empty (click to expand)</summary>

![supraworld_sandbox](https://github.com/user-attachments/assets/45ffd39a-919c-4726-950d-ea77c552a513)

</details>

<details>
<summary>Lua scripting notes (click to expand)</summary>

* Do not use `FindFirstOf("Character")` to get the player, because it's also a newly-created enemy in the fight scenes.
* Debug camera `FindFirstOf("DebugCameraController")` needs valid (reapplied) `CheatManager` property to untoggle.
* Teleport cheat `DebugCameraController.CheatManager:Teleport()` works, but uses collisions and needs line of sight.
* The `K2_TeleportTo` function is unsafe, has to be guarded with `ExecuteInGameThread` and `ExecuteWithDelay`.
* Use F3 key to see the class name of the object you're looking at in the UE4SS console (default `LineTraceMod`).
</details>

There is also UUU ([Universal Unreal Engine 5 Unlocker](https://opm.fransbouma.com/uuuv5.htm)) it supports free camera but can't teleport player in this game.

## Mods

* Supraworld Mods by @w1zml (noclip and better controls): https://github.com/w1zlm/supraworld-mods

## References

* https://github.com/UE4SS-RE/RE-UE4SS/pull/972 Added UE4SS support for UE 5.6 (2025-08-22)
* https://github.com/UE4SS-RE/RE-UE4SS/issues/514 toggledebugcamera not "untoggling"
* https://discord.gg/TBu8mh2UHA ([Making a BP mod discussion](https://discord.com/channels/1148976194050605066/1148978383867351050/1408684105704542270)) UE4SS Discord
* https://github.com/Lpsd/FastTravelAnywhere FastTravelAnywhere Mod for Stalker 2
* https://pwmodding.wiki/docs/category/lua-modding Palworld modding wiki
* https://modding.wiki/en/hogwartslegacy/developers/luaexamples Hogwarts Legacy modding examples

