If you want to create your own nextbot using this base, here is an empty skeleton to use. You can copy/paste this in shared.lua and start working right away.
```lua
if not DrGBase then return end -- return if DrGBase isn't installed
ENT.Base = "drgbase_nextbot" -- DO NOT TOUCH (obviously)

-- Misc --
ENT.Name = "" -- name of the nextbot
ENT.Class = "" -- class of the nextbot (usually the name of the folder)
ENT.Category = "" -- in what category does the nextbot appear?
ENT.Models = {"models/Kleiner.mdl"}
ENT.Skins = {0}
ENT.ModelScale = 1
ENT.RagdollOnDeath = true
ENT.EnableBodyMoveXY = false
ENT.AmbientSounds = {}

-- Stats --
ENT.MaxHealth = 100
ENT.HealthRegen = 0
ENT.Radius = 10000
ENT.Omniscient = false
ENT.ForgetTime = 10
ENT.Flight = false
ENT.FlightMaxPitch = 45
ENT.FlightMinPitch = 45

-- Relationships --
ENT.Factions = {}
ENT.AlliedWithSelfFactions = true
ENT.KnowAlliesPosition = false
ENT.Frightening = false
ENT.EnemyReach = 250
ENT.KeepDistance = 0
ENT.AvoidRadius = 250
ENT.AllyReach = 250

-- Awareness --
ENT.SightFOV = 150
ENT.SightRange = 6000
ENT.EyeBone = ""
ENT.EyeOffset = Vector(0, 0, 0)
ENT.HearingRange = 250
ENT.HearingRangeBullets = 5000

-- Possession --
ENT.PossessionEnabled = false
ENT.Possession = {
  distance = 100,
  offset = Vector(0, 0, 20),
  binds = {}
}

if SERVER then

  -- Misc --
  function ENT:CustomInitialize() end -- use this instead of ENT:Initialize()
  function ENT:CustomThink() end -- use this instead of ENT:Think()
  function ENT:CustomBehaviour() end -- use this instead of ENT:RunBehaviour()
  function ENT:Use(ply) end

  -- AI --
  function ENT:OnStateChange(oldstate, newstate) end
  function ENT:OnAvoidEntity(ent) end
  function ENT:OnPursueEnemy(enemy) end
  function ENT:EnemyInRange(enemy) end
  function ENT:FetchDestination() end
  function ENT:MovingToDestination(pos) end
  function ENT:ReachedDestination(pos) end

  -- Movement --
  function ENT:GroundSpeed(state) end
  function ENT:FlightSpeed(state) end

  -- Possession --
  function ENT:OnPossess(ply) end
  function ENT:OnDispossess(ply) end
  function ENT:PossessionGroundSpeed(sprint) end
  function ENT:PossessionFlightSpeed(sprint) end

  -- Animations --
  function ENT:SyncAnimation(speed, onground, flying) end

  -- Hooks --
  function ENT:OnSpawn() end
  function ENT:OnTakeDamage(dmg, lethal) end -- use this instead of ENT:OnInjured()
  function ENT:AfterTakeDamage(dmg, delay) end
  function ENT:OnDeath(dmg) end -- use this instead of ENT:OnKilled()
  function ENT:DoOnDeath(dmg, delay) end
  function ENT:OnHealthChange(old, new) end
  --function ENT:OnFallDamage(zvelocity, waterlevel) end

  function ENT:OnPlayerContact(ply) end -- use these instead of ENT:OnContact()
  function ENT:OnNPCContact(npc) end
  function ENT:OnNextbotContact(nextbot) end
  function ENT:OnWeaponContact(weapon) end
  function ENT:OnPropContact(prop) end
  function ENT:OnDoorContact(door) end
  function ENT:OnWeaponContact(weapon) end
  function ENT:OnWorldContact(world) end
  function ENT:OnOtherContact(ent) end
  function ENT:OnContactAny(ent) end -- same as ENT:OnContact()

  function ENT:OnSpotEntity(ent) end
  function ENT:OnSeeEntity(ent) end
  function ENT:OnHearEntity(ent, sound) end
  function ENT:OnHearGunshot(ent, bullet) end

  function ENT:OnIgnite() end
  function ENT:OnExtinguish() end
  function ENT:OnLandOnGround() end
  function ENT:OnLeaveGround() end
  function ENT:OnNavAreaChanged(old, new) end
  function ENT:OnOtherKilled(ent) end

  --function ENT:HandleStuck() end

else

  -- Misc --
  function ENT:CustomInitialize() end -- use this instead of ENT:Initialize()
  function ENT:CustomThink() end -- use this instead of ENT:Think()
  function ENT:CustomDraw() end -- use this instead of ENT:Draw()

  -- AI --
  function ENT:OnStateChange(oldstate, newstate) end

  -- Possession --
  function ENT:OnPossess(ply) end
  function ENT:OnDispossess(ply) end
  function ENT:PossessionHUD() end
  function ENT:PossessionRender() end

end

-- DO NOT TOUCH --
if SERVER then
  AddCSLuaFile("shared.lua")
end
DrGBase.Nextbot.Load({
  Name = ENT.Name,
  Class = ENT.Class,
  Category = ENT.Category,
  Killicon = ENT.Killicon
})

```
