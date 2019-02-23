If you want to create your own nextbot using this base, here is an empty skeleton to use. You can copy/paste this in shared.lua and start working right away.
```lua
if not DrGBase then return end -- return if DrGBase isn't installed
ENT.Base = "drgbase_nextbot" -- DO NOT TOUCH (obviously)

-- Misc --
ENT.Name = ""
ENT.Class = ""
ENT.Category = ""
ENT.Models = {"models/player/kleiner.mdl"}
ENT.Skins = {0}
ENT.ModelScale = 1
ENT.CollisionBounds = Vector(15, 15, 72)
ENT.RagdollOnDeath = true
ENT.AnimMatchSpeed = true
ENT.AnimMatchDirection = true
ENT.HeadYaw = "head_yaw"
ENT.HeadPitch = "head_pitch"
ENT.AimYaw = "aim_yaw"
ENT.AimPitch = "aim_pitch"
ENT.Killicon = {
  icon = "HUD/killicons/default",
  color = Color(255, 80, 0, 255)
}
ENT.AmbientSounds = {}

-- Stats --
ENT.MaxHealth = 100
ENT.HealthRegen = 0
ENT.Radius = 10000
ENT.FallDamage = false

-- Movements --
ENT.RunSpeed = 200
ENT.RunAnimation = ACT_RUN
ENT.RunAnimRate = 1
ENT.WalkSpeed = 100
ENT.WalkAnimation = ACT_WALK
ENT.WalkAnimRate = 1
ENT.IdleAnimation = ACT_IDLE
ENT.IdleAnimRate = 1
ENT.JumpAnimation = ACT_JUMP
ENT.JumpAnimRate = 1

-- Climbing --
ENT.ClimbLadders = false
ENT.ClimbWalls = false
ENT.ClimbSpeed = 100
ENT.ClimbAnimation = ACT_CLIMB_UP
ENT.ClimbAnimRate = 1
ENT.StopClimb = 0
ENT.StartClimbAnimation = ""
ENT.StartClimbAnimRate = 1
ENT.StopClimbAnimation = ""
ENT.StopClimbAnimRate = 1

-- Flight --
ENT.Flight = false
ENT.FlightSpeed = 300
ENT.FlightAnimation = ACT_JUMP
ENT.FlightAnimRate = 1
ENT.FlightUpAnimation = ""
ENT.FlightUpPitchThreshold = math.huge
ENT.FlightUpAnimRate = 1
ENT.FlightDownAnimation = ""
ENT.FlightDownPitchThreshold = -math.huge
ENT.FlightDownAnimRate = 1
ENT.FlightHoverAnimation = ""
ENT.FlightHoverAnimRate = 1
ENT.FlightMaxPitch = 45
ENT.FlightMinPitch = -45
ENT.FlightMatchPitch = false
ENT.FlightStrafe = false
ENT.FlightBackward = false
ENT.FlightUp = false
ENT.FlightDown = false

-- AI --
ENT.Factions = {}
ENT.AlliedWithSelfFactions = true
ENT.CommunicateWithAllies = false
ENT.Frightening = false
ENT.EnemyReach = 250
--ENT.EnemyStop = ENT.EnemyReach
ENT.EnemyAvoid = 0
ENT.AllyReach = 250
ENT.ScaredAvoid = 500
ENT.AttackScared = false

-- Weapons --
ENT.UseWeapons = false
ENT.Weapons = {}
ENT.WeaponAccuracy = 1
ENT.WeaponAttachmentLH = "Anim_Attachment_LH"
ENT.WeaponAttachmentRH = "Anim_Attachment_RH"
ENT.DropWeaponOnDeath = false
ENT.AcceptPlayerWeapons = false

-- Detection --
ENT.Omniscient = false
ENT.PursueTime = 10
ENT.SearchTime = 50
ENT.SightFOV = 150
ENT.SightRange = 6000
ENT.EyeBone = ""
ENT.EyeOffset = Vector(0, 0, 0)
ENT.EyeAngle = Angle(0, 0, 0)
ENT.HearingRange = 250
ENT.HearingRangeBullets = 5000

-- Possession --
ENT.PossessionEnabled = false
ENT.PossessionPrompt = true
ENT.PossessionViews = {}
ENT.PossessionBinds = {}

if SERVER then

  -- Misc --
  function ENT:CustomInitialize() end -- use this instead of ENT:Initialize()
  function ENT:CustomThink() end -- use this instead of ENT:Think()
  function ENT:CustomBehaviour() end -- use this instead of ENT:RunBehaviour()
  function ENT:Use(ply, ent) end

  -- AI --
  function ENT:OnStateChange(oldstate, newstate) end
  function ENT:OnAvoidScaredOf(ent) end
  function ENT:OnAvoidEnemy(enemy) end
  function ENT:OnPursueEnemy(enemy) end
  function ENT:EnemyInRange(enemy) end
  function ENT:FetchDestination() end
  function ENT:MovingToDestination(pos) end
  function ENT:ReachedDestination(pos) end
  --function ENT:ShouldRun(state) end

  -- Movement --
  --function ENT:CanMove(ply) end
  --function ENT:HandleStuck() end
  function ENT:OnStartClimbing(ladder) end
  function ENT:WhileClimbing(ladder, state, data) end
  function ENT:OnStopClimbing(ladder) end

  -- Possession --
  function ENT:OnPossess(ply) end
  function ENT:OnDispossess(ply) end
  function ENT:PossessionThink(ply, tr) end

  -- Hooks --
  function ENT:OnSpawn() end
  function ENT:OnTakeDamage(dmg, hitgroups, bone) end -- use this instead of ENT:OnInjured()
  function ENT:AfterTakeDamage(dmg, hitgroups, bone, delay) end
  function ENT:OnDeath(dmg, hitgroups, bone) end -- use this instead of ENT:OnKilled()
  function ENT:DoOnDeath(dmg, hitgroups, bone, delay) end
  function ENT:OnHealthChange(old, new) end
  function ENT:OnFallDamage(dmg) end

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
  function ENT:PossessionThink(ply, tr) end 
  function ENT:PossessionRender(view, i) end
  function ENT:PossessionHUD(view, i) end

end

-- DO NOT TOUCH --
if SERVER then
  AddCSLuaFile("shared.lua")
end
DrGBase.Nextbots.Load({
  Name = ENT.Name,
  Class = ENT.Class,
  Category = ENT.Category,
  Killicon = ENT.Killicon,
  Models = ENT.Models
})

```
