Download UE4SS here: https://github.com/UE4SS-RE/RE-UE4SS/releases/. I use [zDEV-UE4SS_v3.0.1-462-gd62187b.zip](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/experimental-latest/zDEV-UE4SS_v3.0.1-464-gc343a32.zip), it has a separate console, you just press `Restart All Mods` after editing the files.


Sadly, `ghost`, `fly` and other built-in UE cheats don't work. So this UE4SS mod binds key R to remove early access wall and C to toggle noclip mode.

Put `ue4ss` folder and `dwmapi.dll` next to `Supraworld-Win64-Shipping.exe`. Add mod folder `ue4ss/Mods/Supraworld/Scirpts/`, enable `Supraworld` mod in configs, add those files:

* `main.lua`:

```lua
require("VolumeRemover")
require("NoClipFlyMod")
```

* `VolumeRemover.lua`:
```lua
-- The class name of the blocking volumes you want to remove.
local volumeClassName = "SupraEABlockingVolume_C"

-- This function will find and destroy all instances of the specified volume class.
local function removeBlockingVolumes()
    print("[VolumeRemover] Searching for " .. volumeClassName .. " actors...")

    -- GetAllOf returns a table containing all currently loaded actors of that class.
    local volumes = FindAllOf(volumeClassName)

    if #volumes > 0 then
        print("[VolumeRemover] Found " .. #volumes .. " volumes. Destroying them now...")
        
        -- Loop through every volume we found.
        for _, volume in ipairs(volumes) do
            -- K2_DestroyActor() is the standard Unreal Engine function to remove an actor from the world.
            if volume and volume.IsValid then
                volume:K2_DestroyActor()
            end
        end
        
        print("[VolumeRemover] Destruction complete.")
    else
        print("[VolumeRemover] No " .. volumeClassName .. " actors were found at this time.")
    end
end

RegisterKeyBind(Key.R, removeBlockingVolumes)

print("[VolumeRemover] Press R to remove blocking volumes")
```

* `NoClipFlyMod.lua`:

```lua
local noclip = false
local flySpeed = 2000

-- Find the player character
local function getPlayer()
    return FindFirstOf("Character")
end

-- Get player controller
local function getPlayerController()
    return FindFirstOf("PlayerController")
end

local function moveUp()
    if not noclip then return end
    local p = getPlayer()
    if not p then return end
    if not p.CharacterMovement then return end
    p.CharacterMovement:AddImpulse({X = 0, Y = 0, Z = flySpeed}, true)
end

local function moveDown()
    if not noclip then return end
    local p = getPlayer()
    if not p then return end
    if not p.CharacterMovement then return end
    p.CharacterMovement:AddImpulse({X = 0, Y = 0, Z = -flySpeed}, true)
end

-- Enable noclip: collisions off, flying mode
local function enableNoclip()
    local p = getPlayer()
    if not p then return end
    p:SetActorEnableCollision(false)
    if p.CharacterMovement then
        p.CharacterMovement:SetMovementMode(5, 0) -- MOVE_Flying
        p.CharacterMovement.bCheatFlying = true
        p.CharacterMovement.MaxFlySpeed = flySpeed
        p.CharacterMovement.BrakingDecelerationFlying = flySpeed * 2
        p.CharacterMovement.MaxAcceleration = flySpeed * 4
        p.CharacterMovement.GravityScale = 0.0
        p.CharacterMovement.bOrientRotationToMovement = false
        p.CharacterMovement.bUseControllerDesiredRotation = true
    end
    noclip = true
    print("[NoclipFlyMod] Noclip ON - Use WASD + Space/X for 3D camera movement")
end

-- Disable noclip: collisions on, walking mode
local function disableNoclip()
    local p = getPlayer()
    if not p then return end
    p:SetActorEnableCollision(true)
    if p.CharacterMovement then
        p.CharacterMovement:SetMovementMode(1, 0) -- MOVE_Walking
        p.CharacterMovement.bCheatFlying = false
        p.CharacterMovement.GravityScale = 1.0
        p.CharacterMovement.bOrientRotationToMovement = true
        p.CharacterMovement.bUseControllerDesiredRotation = false
    end
    noclip = false
    print("[NoclipFlyMod] Noclip OFF")
end

-- Toggle noclip
local function toggleNoclip()
    if noclip then
        disableNoclip()
    else
        enableNoclip()
    end
end

-- Bind keys - override default WASD with custom camera-relative movement
RegisterKeyBind(Key.C, toggleNoclip)
RegisterKeyBind(Key.SPACE, moveUp)
RegisterKeyBind(Key.X, moveDown)

print("[NoclipFlyMod] Press C to toggle noclip")
print("[NoclipFlyMod] WASD moves relative to camera direction")
print("[NoclipFlyMod] Space = up, X = down")
```

Up/Down bind on Space/X, it's still quirky, only works in bursts while flying, but you can explore OOB.

<details>

<summary>This is how sandbox looks without blocking volumes (it's playable but there's not much to do there)</summary>

![supraworld_sandbox](https://github.com/user-attachments/assets/45ffd39a-919c-4726-950d-ea77c552a513)

</details>