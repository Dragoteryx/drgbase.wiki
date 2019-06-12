This is a template file you can use to create your own nextbots:
```lua
if not DrGBase then return end -- return if DrGBase isn't installed
ENT.Base = "drgbase_nextbot" -- DO NOT TOUCH (obviously)

-- Misc --
ENT.Name = "Template"
ENT.Category = "Other"
ENT.Models = {"models/player/kleiner.mdl"}
ENT.VPhysics = false
ENT.ModelScale = 1
ENT.Skins = {0}
ENT.BloodColor = BLOOD_COLOR_RED
ENT.CollisionBounds = Vector(10, 10, 72)
ENT.RagdollOnDeath = true

-- Sounds --
DrGBase.IncludeFile("sounds.lua")
ENT.OnSpawnSounds = {}
ENT.OnIdleSounds = {}
ENT.IdleSoundDelay = 2
ENT.ClientIdleSounds = false
ENT.OnDamageSounds = {}
ENT.DamageSoundDelay = 0.25
ENT.OnDeathSounds = {}
ENT.Footsteps = {}

-- Stats --
ENT.SpawnHealth = 100
ENT.HealthRegen = 0
ENT.FallDamage = false
ENT.ShoveResistance = false
ENT.DamageMultipliers = {}

-- AI --
ENT.BehaviourTree = "BaseAI"
ENT.Omniscient = false
ENT.SpotDuration = 30
ENT.RangeAttackRange = 300
ENT.MeleeAttackRange = 150
ENT.ReachEnemyRange = 150
ENT.AvoidEnemyRange = 100
ENT.FollowPlayers = false

-- Relationships --
ENT.Factions = {}
ENT.Frightening = false
ENT.AllyDamageTolerance = 0.33
ENT.AfraidDamageTolerance = 0.33
ENT.NeutralDamageTolerance = 0.33

-- Locomotion --
ENT.Acceleration = 400
ENT.Deceleration = 400
ENT.JumpHeight = 58
ENT.StepHeight = 20
ENT.MaxYawRate = 250
ENT.DeathDropHeight = 200
ENT.AvoidObstacles = true

-- Movements/animations --
DrGBase.IncludeFile("movements.lua")
ENT.WalkSpeed = 100
ENT.WalkAnimation = ACT_WALK
ENT.WalkAnimRate = 1
ENT.RunSpeed = 200
ENT.RunAnimation = ACT_RUN
ENT.RunAnimRate = 1
ENT.IdleAnimation = ACT_IDLE
ENT.IdleAnimRate = 1
ENT.JumpAnimation = ACT_JUMP
ENT.JumpAnimRate = 1
ENT.AnimMatchSpeed = true
ENT.AnimMatchDirection = true

-- Climbing --
ENT.ClimbLedges = false
ENT.ClimbLedgesMaxHeight = math.huge
ENT.ClimbLedgesMinHeight = 0
ENT.ClimbLadders = false
ENT.ClimbLaddersUp = true
ENT.LaddersUpDistance = 20
ENT.ClimbLaddersUpMaxHeight = math.huge
ENT.ClimbLaddersUpMinHeight = 0
ENT.ClimbLaddersDown = false
ENT.LaddersDownDistance = 20
ENT.ClimbLaddersDownMaxHeight = math.huge
ENT.ClimbLaddersDownMinHeight = 0
ENT.ClimbSpeed = 60
ENT.ClimbUpAnimation = ACT_CLIMB_UP
ENT.ClimbDownAnimation = ACT_CLIMB_DOWN
ENT.ClimbAnimRate = 1
ENT.ClimbOffset = Vector(0, 0, 0)

-- Detection --
ENT.SightFOV = 150
ENT.SightRange = math.huge
ENT.MinLuminosity = 0
ENT.MaxLuminosity = 1
ENT.EyeBone = ""
ENT.EyeOffset = Vector(0, 0, 0)
ENT.EyeAngle = Angle(0, 0, 0)
ENT.HearingCoefficient = 1

-- Weapons --
ENT.UseWeapons = false
ENT.Weapons = {}
ENT.WeaponAccuracy = 1
ENT.WeaponAttachment = "Anim_Attachment_RH"
ENT.DropWeaponOnDeath = false
ENT.AcceptPlayerWeapons = false

-- Possession --
ENT.PossessionEnabled = false
ENT.PossessionPrompt = true
ENT.PossessionMovement = POSSESSION_MOVE_NSEW
ENT.PossessionViews = {}
ENT.PossessionBinds = {}

if SERVER then

  function ENT:CustomInitialize() end
  function ENT:CustomThink() end
  function ENT:CustomUse() end

  -- These hooks are called when the nextbot is attacking (inside the coroutine)
  function ENT:OnMeleeAttack(enemy) end
  function ENT:OnRangeAttack(enemy) end
  function ENT:OnChaseEnemy(enemy) end
  function ENT:OnAvoidEnemy(enemy) end

  -- These hooks are called while the nextbot is patrolling (inside the coroutine)
  function ENT:OnReachedPatrol(pos) end
  function ENT:WhilePatrolling(pos) end
  function ENT:OnPatrolUnreachable(pos) end

  -- These hooks are called when the current enemy changes (outside the coroutine)
  function ENT:OnNewEnemy(enemy) end
  function ENT:OnEnemyChange(oldEnemy, newEnemy) end
  function ENT:OnLastEnemy(enemy) end

  -- Those hooks are called inside the coroutine
  function ENT:OnSpawn() end
  function ENT:OnMove() end
  function ENT:OnIdle()
    self:AddPatrolPos(self:RandomPos(1500))
  end

  -- Called outside the coroutine
  function ENT:OnTakeDamage(dmg) end
  function ENT:OnFatalDamage(dmg) end
  
  -- Called inside the coroutine
  function ENT:AfterTakeDamage(dmg, delay)
  function ENT:OnDeath(dmg, delay) end
  function ENT:OnDowned(dmg, delay) end

else

  function ENT:CustomInitialize() end
  function ENT:CustomThink() end
  function ENT:CustomUse() end
  function ENT:CustomDraw() end

end

-- DO NOT TOUCH --
AddCSLuaFile()
DrGBase.AddNextbot(ENT)
```