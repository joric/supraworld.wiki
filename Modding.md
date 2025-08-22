Download UE4SS here: https://github.com/UE4SS-RE/RE-UE4SS/releases/

Put it next to the `Supraworld-Win64-Shipping.exe`. Add custom mod (I use `ue4ss/Mods/Supraworld/Scirpts/main.lua`), enable it in configs.

I use [zDEV-UE4SS_v3.0.1-462-gd62187b.zip](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/experimental-latest/zDEV-UE4SS_v3.0.1-464-gc343a32.zip), it has a separate console, you just press `Restart All Mods` after editing the file.

This UE4SS script binds key R to remove blocking volumes and C to toggle propell and noclip mode.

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


-- The strength of the forward "kick". Adjust as needed.
local kickStrength = 5000.0

-- A state variable to track if we are currently phasing (collision off).
local isPhasing = false

-- Find the player character
local function getPlayer()
    return FindFirstOf("Character")
end

-- This function will handle both starting and stopping the phase
local function togglePhase()
    local p = getPlayer()
    if not p then return end

    if isPhasing == false then
        -- First press: Start phasing
        local movementComponent = p.CharacterMovement
        if not movementComponent then return end

        local pc = p.Controller
        if not pc then return end

        local controlRotation = pc:GetControlRotation()

        -- Calculate the forward vector
        local yawRad = math.rad(controlRotation.Yaw)
        local pitchRad = math.rad(controlRotation.Pitch)
        local forwardVector = {
            X = math.cos(yawRad) * math.cos(pitchRad),
            Y = math.sin(yawRad) * math.cos(pitchRad),
            Z = math.sin(pitchRad)
        }

        -- Calculate the final impulse
        local impulse = {
            X = forwardVector.X * kickStrength,
            Y = forwardVector.Y * kickStrength,
            Z = forwardVector.Z * kickStrength
        }

        -- 1. Disable collision
        p:SetActorEnableCollision(false)

        -- 2. Apply the impulse
        movementComponent:AddImpulse(impulse, true)

        -- 3. Update our state to remember that we are now phasing
        isPhasing = true
        print("[PhaseMod] Phasing started. Press C again to stop.")

    else
        -- Second press: Stop phasing
        
        -- 1. Re-enable collision
        p:SetActorEnableCollision(true)

        -- 2. Update our state to remember that we are no longer phasing
        isPhasing = false
        print("[PhaseMod] Phasing stopped.")
    end
end

-- Bind the toggle function to the C key
RegisterKeyBind(Key.C, togglePhase)

print("[PhaseMod] Press C to phase forward, press C again to re-enable collision.")
```

<details>

<summary>This is how sandbox looks without blocking volumes (it's playable but there's not much to do there)</summary>

![supraworld_sandbox](https://github.com/user-attachments/assets/45ffd39a-919c-4726-950d-ea77c552a513)

</details>