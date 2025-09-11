This article is about modding the game with UE4SS and (occasionally) Cheat Engine.

* **New!** Supraworld Mods by @w1zml (noclip with in-game controls): https://github.com/w1zlm/supraworld-mods

## UE4SS

Download UE4SS UE5.6 experimental release ([#972](https://github.com/UE4SS-RE/RE-UE4SS/pull/972)) here: https://github.com/UE4SS-RE/RE-UE4SS/releases/

I use [zDEV-UE4SS_v3.0.1-526-g0967ff5.zip](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/experimental-latest/zDEV-UE4SS_v3.0.1-526-g0967ff5.zip). New game engine (UE 5.6.1) need editing `UE4SS-settings.ini`:

```ini
[EngineVersionOverride]
MajorVersion = 5
MinorVersion = 6
```

Put `ue4ss` folder and `dwmapi.dll` next to `Supraworld-Win64-Shipping.exe`. Copy `main.lua` to `Mods/Supraworld/Scripts` (use empty `enabled.txt` to enable mod, or just copy the whole [Supraworld](https://github.com/joric/supraworld/blob/main/scripts/ue4ss/Mods/Supraworld) directory). You need `main.lua` as the root script.

Sadly, built in console cheats, such as `ghost` and `fly` don't work. You can try `toggledebugcamera` but it's doesn't untoggle ([#514](https://github.com/UE4SS-RE/RE-UE4SS/issues/514)), so you need scripts.

### Debug Camera

Use middle click to toggle noclip, mouse wheel to change speed, left click to teleport.

* https://github.com/joric/supraworld/blob/main/scripts/ue4ss/Mods/Supraworld/Scripts/main.lua

### Noclip

Experimental teleport script (uses debug camera and line trace). Mouse wheel to fly, left mouse button to teleport:

* https://github.com/joric/supraworld/blob/main/scripts/ue4ss/Mods/Supraworld/Scripts/noclip.test.lua

### Sponge Suit

Apparently, the amount of liquid is stored in double, as 3FF0 is high 16 bits of double 1.0. Addresses may vary.

<details>
<summary>Cheat Engine, search for 2 bytes, 3FF0 and 0 repeatedly. Freeze the value at 3FF0 (means sponge suit is full).</summary>

```xml
<?xml version="1.0" encoding="utf-8"?>
<CheatTable CheatEngineTableVersion="46">
  <CheatEntries>
    <CheatEntry>
      <ID>0</ID>
      <Description>"Infinite Suit"</Description>
      <ShowAsHex>1</ShowAsHex>
      <VariableType>2 Bytes</VariableType>
      <Address>1DC71BDE6EE</Address>
    </CheatEntry>
  </CheatEntries>
  <UserdefinedSymbols/>
</CheatTable>
```
</details>

You can also use ue4ss scripting to refill Sponge Suit, it's much more convenient:

```lua
local suit = FindFirstOf("Equippable_SpongeSuit_C")
if suit and suit:IsValid() then
    suit:SetCurrentFill(1.0)
end
```

See API in `Supraworld/Plugins/GameFeatures/Supraworld/Supraworld/Content/Abilities/SpongeSuit/Equippable_SpongeSuit`.

### Spawning

Use `StaticFindObject` and deferred spawning:

```lua
local statics = UEHelpers.GetGameplayStatics
local actorClass = StaticFindObject('/Supraworld/Levelobjects/Carriables/ButtonBattery.ButtonBattery_C')
local transform = UEHelpers.GetKismetMathLibrary:MakeTransform(Location, Rotation, Scale)
local deferredActor = statics.BeginDeferredActorSpawnFromClass(world, actorClass, transform, 0, nil, 0)
statics.FinishSpawningActor(deferredActor, transform, 0)
```

It also has to be guarded with timeout and run in a game thread. See scripts in [scripts](https://github.com/joric/supraworld/blob/main/scripts/ue4ss/Mods/Supraworld/Scripts) directory for details.

![supraworld_spawning](https://github.com/user-attachments/assets/7c1f15ff-3b41-49fb-aa31-4d62e2fcbdf4)

### Fast Travel

Open ingame map, point cursor to location, press Z. VERY experimental, but works as a charm.

* https://github.com/joric/supraworld/blob/main/scripts/ue4ss/Mods/Supraworld/Scripts/fasttravel.lua

https://github.com/user-attachments/assets/048e6266-74bb-40d1-a8b3-d3fbe9c04d60

### Notes

* Do not use `FindFirstOf("Character")` to get the player, because it's also a newly-created enemy in the fight scenes.
* Debug camera `FindFirstOf("DebugCameraController")` needs valid (reapplied) `CheatManager` property to untoggle.
* Teleport cheat `DebugCameraController.CheatManager:Teleport()` works, but uses collisions and needs line of sight.
* The `K2_TeleportTo` function is unsafe, has to be guarded with `ExecuteInGameThread` and `ExecuteWithDelay`.
* Use F3 key to see the class name of the object you're looking at in the UE4SS console (default `LineTraceMod`).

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

