If you want to create your own nextbot using this base, here is an empty skeleton to use. You can copy/paste this in shared.lua and start working right away.
```lua
if not DrGBase then return end -- return if DrGBase isn't installed
ENT.Base = "drgbase_nextbot" -- DO NOT TOUCH (obviously)

-- Misc --
ENT.Name = "" -- name of the nextbot
ENT.Class = "" -- class of the nextbot (usually the name of the folder)
ENT.Category = "" -- in what category does the nextbot appear?
ENT.Models = { -- list of models, add as many as you want
  "models/Kleiner.mdl"
}
ENT.Skins = {0} -- list of skins, add as many as you want
ENT.ModelScale = 1 -- model scale on spawn
ENT.Killicon = { -- killicon
  icon = "HUD/killicons/default",
  color = Color(255, 80, 0, 255)
}
ENT.RagdollOnDeath = true -- does the nextbot ragdoll on death or just gets removed?
ENT.EnableBodyMoveXY = false -- whether or not to use ENT:BodyMoveXY
ENT.AmbientSounds = {} -- list of sounds to play

-- Stats --
ENT.MaxHealth = 100 -- maximum health
ENT.HealthRegen = 0 -- how much health does the nextbot regen every second
ENT.Radius = 10000 -- entities further away will be ignored by the nextbot
ENT.Omniscient = false -- whether or not the nextbot needs to spot entities to attack them
ENT.ForgetTime = 10 -- after how long will the nextbot lose an entity it's following?
ENT.Flight = false -- whether or not the nextbot can fly
ENT.FlightMaxPitch = 45 -- max pitch up
ENT.FlightMinPitch = 45 -- max pitch down

-- Relationships --
ENT.Factions = { -- list of factions, add as many as you want
  "DrGBase"
}
ENT.AlliedWithSelfFactions = true -- whether or not the nextbot is allied with its factions by default
ENT.KnowAlliesPosition = false -- whether or not the nextbot always knows where its allies are
ENT.Frightening = true -- whether or not entities that the nextbot hates are afraid of it
ENT.EnemyReach = 250 -- at which range does the nextbot consider it has reached its enemy
ENT.KeepDistance = 125 -- minimum distance between the nextbot and an enemy
ENT.AvoidRadius = 250 -- minimum distance between the nextbot and an entity it is scared of
ENT.AllyReach = 0 -- at which range does the nextbot consider it has reached an ally

-- Awareness --
ENT.SightFOV = 150 -- field of view
ENT.SightRange = 6000 -- view distance
ENT.EyeBone = "" -- use this to link the eyes to a bone
ENT.EyeOffset = Vector(0, 0, 0) -- eyes offset
ENT.HearingRange = 250 -- from how far can the nextbot hear sounds?
ENT.HearingRangeBullets = 5000 -- from how far can the nextbot hear gunshots?

-- Possession --
ENT.PossessionEnabled = true -- can this nextbot be possessed?
ENT.Possession = {
  distance = 100, -- camera distance from nextbot
  offset = Vector(0, 30, 20), -- camera origin offset
  binds = {} -- list of binds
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
