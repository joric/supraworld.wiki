Download UE4SS here (search for UE5.6 release): https://github.com/UE4SS-RE/RE-UE4SS/releases/

I use [zDEV-UE4SS_v3.0.1-462-gd62187b.zip](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/experimental-latest/zDEV-UE4SS_v3.0.1-464-gc343a32.zip), it has a separate console, you just press `Restart All Mods` after editing the files.

Sadly, `ghost`, `fly` and other built-in UE cheats don't work. You can try `toggledebugcamera`, but it doesn't turn off ([#514](https://github.com/UE4SS-RE/RE-UE4SS/issues/514)).

This UE4SS mod binds key R to remove early access wall and C to toggle noclip mode (Space and Ctrl to move up/down).

* https://github.com/joric/supraworld/tree/main/scripts/ue4ss/Mods/Supraworld

Put `ue4ss` folder and `dwmapi.dll` next to `Supraworld-Win64-Shipping.exe`. Copy main.lua to `ue4ss/Mods/Supraworld`:

* `main.lua`

```lua
local UEHelpers = require("UEHelpers")
local removed = false
local function removeBlockingVolumes()
    if removed then return end
    for _, volume in ipairs(FindAllOf("SupraEABlockingVolume_C")) do
        volume:K2_DestroyActor()
    end
    removed = true
end

local function toggleDebugCamera()
    local char = FindFirstOf("Character")
    if inDebugCamera then
        inDebugCamera = false
        local pc = FindFirstOf("DebugCameraController")
        if not pc then return end
        if not pc.CheatManager:IsValid() then
            pc.CheatManager = StaticConstructObject(StaticFindObject("/Script/Engine.CheatManager"), pc)
            print('selected camera name', pc:GetClass():GetFullName())
        end
        local loc = pc.PlayerCameraManager:GetCameraLocation()
        local rot = pc.PlayerCameraManager:GetCameraRotation()
        pc.CheatManager:DisableDebugCamera()
        ExecuteWithDelay(100,function()
            ExecuteInGameThread(function()
                if loc and rot and char and char:IsValid() then
                    char:K2_TeleportTo(loc, rot)
                    char.CharacterMovement:SetMovementMode(1, 0)
                end
            end)
        end)
    else
        inDebugCamera = true
        removeBlockingVolumes()
        UEHelpers.GetPlayerController().CheatManager:EnableDebugCamera()
        char.CharacterMovement:SetMovementMode(0, 0)
    end
end

RegisterKeyBind(Key.C, toggleDebugCamera)
```

<details>

<summary>This is how sandbox looks without blocking volumes (it's playable but there's not much to do there though)</summary>

![supraworld_sandbox](https://github.com/user-attachments/assets/45ffd39a-919c-4726-950d-ea77c552a513)

</details>

### Mods

* Supraland Mods by @w1zml (better controls): https://github.com/w1zlm/supraworld-mods

