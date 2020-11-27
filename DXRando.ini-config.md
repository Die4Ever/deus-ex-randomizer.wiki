Look for object/class names [here](https://www.ign.com/wikis/deus-ex/PC_Cheats#Enable_Cheats) or [here](https://deusex.fandom.com/wiki/Deus_Ex_console_commands)

[DXRMemes](https://github.com/Die4Ever/deus-ex-randomizer/blob/master/DeusEx/Classes/DXRMemes.uc#L235) also has a lot of class names in it that you can try out in the config

For an exhaustive list of object/class names, see [the Full List of Classes wiki page here](https://github.com/Die4Ever/deus-ex-randomizer/wiki/Full-List-of-Classes)

# Some Things to Try

In the `[DeusEx.DXREnemies]` section, try this for adding random MIBs:

`randomenemies[0]=(Type="MIB",chance=10)`

To make the swimming skill much cheaper, try this:

```
[DeusEx.DXRSkills]
SkillCostMultipliers[0]=(Type="SkillSwimming",Percent=10,minLevel=1,maxLevel=3)
```

You can also adjust the percent chances for banned skills and banned skill levels

```
[DeusEx.DXRSkills]
banned_skill_chances=0
banned_skill_level_chances=15
```

To swap characters around each map:

```
[DeusEx.DXRSwapItems]
swap_actors[2]=ScriptedPawn
```

For less items towards the end of the game:

```
[DeusEx.DXRReduceItems]
mission_scaling[10]=50
mission_scaling[11]=50
mission_scaling[12]=50
mission_scaling[13]=50
mission_scaling[14]=50
mission_scaling[15]=50
```

For less 10mm ammo:

```
[DeusEx.DXRReduceItems]
ammo_reductions[0]=(Type="Ammo10mm",Percent=50)
```

For less crowbars:

```
[DeusEx.DXRReduceItems]
reduce_items[0]=(Type="WeaponCrowbar",Percent=50)
```

To reduce how many medkits you can carry at once:

```
[DeusEx.DXRReduceItems]
max_copies[0]=(Type="MedKit",Percent=50)
```

To reduce the maximum amount of 10mm ammo you can carry:

```
[DeusEx.DXRReduceItems]
max_ammo[0]=(Type="Ammo10mm",Percent=50)
```

To make all the metal crates destructible:

```
[DeusEx.DXRFixup]
DecorationsOverwrites[2]=(Type="CrateUnbreakableMed",bInvincible=False,HitPoints=200,minDamageThreshold=0,bFlammable=False,Flammability=30.000000,bExplosive=False,explosionDamage=100,explosionRadius=768.000000,bPushable=True)
DecorationsOverwrites[3]=(Type="CrateUnbreakableSmall",bInvincible=False,HitPoints=200,minDamageThreshold=0,bFlammable=False,Flammability=30.000000,bExplosive=False,explosionDamage=100,explosionRadius=768.000000,bPushable=True)
```

To fix crashes with autosaving, try something like this:

```
[DeusEx.DXRAutosave]
save_delay=3.000000
```

To prevent robots from respawning:

```
[DeusEx.DXREnemyRespawn]
dont_respawn[0]=Robot
```

`[DeusEx.DXRHordeMode]` has some settings you can play with like the `enemies` list of enemy types, the `Items` list of what to spawn between waves. If you want to adjust the difficulty you can try changing settings like `time_between_waves`, `damage_timer` (lower number is more difficult), `skill_points_award`, `items_per_wave`, `difficulty_per_wave` which affects how many enemies are spawned in each wave, and `wine_bottles_per_enemy`.

If you want to change the map that Horde Mode is played on, change `map_name`, and then you'll also want to change `starting_location` usually this will work:

```
starting_location=(X=0,Y=0,Z=0)
```

You'll also want to adjust the list of `lock_doors` (probably just set them all to `None`), and `unlock_doors` (probably just set them all to `None`).

`[DeusEx.DXREntranceRando]` also has interesting settings to try to avoid soft-locks, I'm still working on the defaults for this.

# Default v1.4.4 DXRando.ini file

(located in `Documents\Deus Ex\System\DXRando.ini`)

```
[DeusEx.DXRFlags]
config_version=10404

[DeusEx.DXRando]
modules_to_load[0]=DXRKeys
modules_to_load[1]=DXREnemies
modules_to_load[2]=DXRSkills
modules_to_load[3]=DXRPasswords
modules_to_load[4]=DXRAugmentations
modules_to_load[5]=DXRSwapItems
modules_to_load[6]=DXRReduceItems
modules_to_load[7]=DXRNames
modules_to_load[8]=DXRFixup
modules_to_load[9]=DXRAutosave
modules_to_load[10]=DXRMemes
modules_to_load[11]=DXREntranceRando
modules_to_load[12]=DXRHordeMode
modules_to_load[13]=DXRKillBobPage
modules_to_load[14]=DXREnemyRespawn
modules_to_load[15]=
modules_to_load[16]=
modules_to_load[17]=
modules_to_load[18]=
modules_to_load[19]=
modules_to_load[20]=
modules_to_load[21]=
modules_to_load[22]=
modules_to_load[23]=
modules_to_load[24]=
modules_to_load[25]=
modules_to_load[26]=
modules_to_load[27]=
modules_to_load[28]=
modules_to_load[29]=
modules_to_load[30]=
config_version=10404

[DeusEx.DXRActorsBase]
skipactor_types[0]=BarrelAmbrosia
skipactor_types[1]=BarrelVirus
skipactor_types[2]=NanoKey
skipactor_types[3]=
skipactor_types[4]=
skipactor_types[5]=

[DeusEx.DXRKeys]
config_version=10404

[DeusEx.DXREnemies]
chance_clone_nonhumans=70
enemy_multiplier=1
randommelees[0]=(Type="WeaponBaton",chance=25)
randommelees[1]=(Type="WeaponCombatKnife",chance=25)
randommelees[2]=(Type="WeaponCrowbar",chance=25)
randommelees[3]=(Type="WeaponSword",chance=25)
randommelees[4]=(Type="",chance=0)
randommelees[5]=(Type="",chance=0)
randommelees[6]=(Type="",chance=0)
randommelees[7]=(Type="",chance=0)
randomweapons[0]=(Type="WeaponPistol",chance=11)
randomweapons[1]=(Type="WeaponAssaultGun",chance=11)
randomweapons[2]=(Type="WeaponMiniCrossbow",chance=11)
randomweapons[3]=(Type="WeaponGEPGun",chance=4)
randomweapons[4]=(Type="WeaponAssaultShotgun",chance=5)
randomweapons[5]=(Type="WeaponEMPGrenade",chance=5)
randomweapons[6]=(Type="WeaponFlamethrower",chance=4)
randomweapons[7]=(Type="WeaponGasGrenade",chance=5)
randomweapons[8]=(Type="WeaponHideAGun",chance=5)
randomweapons[9]=(Type="WeaponLAM",chance=5)
randomweapons[10]=(Type="WeaponLAW",chance=4)
randomweapons[11]=(Type="WeaponNanoVirusGrenade",chance=5)
randomweapons[12]=(Type="WeaponPepperGun",chance=5)
randomweapons[13]=(Type="WeaponPlasmaRifle",chance=5)
randomweapons[14]=(Type="WeaponRifle",chance=5)
randomweapons[15]=(Type="WeaponSawedOffShotgun",chance=5)
randomweapons[16]=(Type="WeaponShuriken",chance=5)
randomweapons[17]=(Type="",chance=0)
randomweapons[18]=(Type="",chance=0)
randomweapons[19]=(Type="",chance=0)
randomweapons[20]=(Type="",chance=0)
randomweapons[21]=(Type="",chance=0)
randomweapons[22]=(Type="",chance=0)
randomweapons[23]=(Type="",chance=0)
randomweapons[24]=(Type="",chance=0)
randomweapons[25]=(Type="",chance=0)
randomweapons[26]=(Type="",chance=0)
randomweapons[27]=(Type="",chance=0)
randomweapons[28]=(Type="",chance=0)
randomweapons[29]=(Type="",chance=0)
randomweapons[30]=(Type="",chance=0)
randomweapons[31]=(Type="",chance=0)
randomenemies[0]=(Type="ThugMale",chance=10)
randomenemies[1]=(Type="ThugMale2",chance=10)
randomenemies[2]=(Type="ThugMale3",chance=10)
randomenemies[3]=(Type="Greasel",chance=6)
randomenemies[4]=(Type="Gray",chance=3)
randomenemies[5]=(Type="Karkian",chance=3)
randomenemies[6]=(Type="SpiderBot",chance=6)
randomenemies[7]=(Type="MilitaryBot",chance=3)
randomenemies[8]=(Type="SpiderBot2",chance=3)
randomenemies[9]=(Type="SecurityBot2",chance=3)
randomenemies[10]=(Type="SecurityBot3",chance=3)
randomenemies[11]=(Type="SecurityBot4",chance=3)
randomenemies[12]=(Type="",chance=0)
randomenemies[13]=(Type="",chance=0)
randomenemies[14]=(Type="",chance=0)
randomenemies[15]=(Type="",chance=0)
randomenemies[16]=(Type="",chance=0)
randomenemies[17]=(Type="",chance=0)
randomenemies[18]=(Type="",chance=0)
randomenemies[19]=(Type="",chance=0)
randomenemies[20]=(Type="",chance=0)
randomenemies[21]=(Type="",chance=0)
randomenemies[22]=(Type="",chance=0)
randomenemies[23]=(Type="",chance=0)
randomenemies[24]=(Type="",chance=0)
randomenemies[25]=(Type="",chance=0)
randomenemies[26]=(Type="",chance=0)
randomenemies[27]=(Type="",chance=0)
randomenemies[28]=(Type="",chance=0)
randomenemies[29]=(Type="",chance=0)
randomenemies[30]=(Type="",chance=0)
randomenemies[31]=(Type="",chance=0)
defaultOrders=Wandering
config_version=10404

[DeusEx.DXRSkills]
SkillCostMultipliers[0]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[1]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[2]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[3]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[4]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[5]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[6]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[7]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[8]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[9]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[10]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[11]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[12]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[13]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[14]=(Type="",Percent=100,minLevel=1,maxLevel=3)
SkillCostMultipliers[15]=(Type="",Percent=100,minLevel=1,maxLevel=3)
config_version=10404

[DeusEx.DXRPasswords]
config_version=10404

[DeusEx.DXRAugmentations]
config_version=10404

[DeusEx.DXRSwapItems]
swap_actors[0]=Engine.Inventory
swap_actors[1]=Containers
swap_actors[2]=
swap_actors[3]=
swap_actors[4]=
swap_actors[5]=
swap_actors[6]=
swap_actors[7]=
swap_actors[8]=
swap_actors[9]=
swap_actors[10]=
swap_actors[11]=
swap_actors[12]=
swap_actors[13]=
swap_actors[14]=
swap_actors[15]=
config_version=10404

[DeusEx.DXRReduceItems]
mission_scaling[0]=100
mission_scaling[1]=100
mission_scaling[2]=100
mission_scaling[3]=100
mission_scaling[4]=100
mission_scaling[5]=100
mission_scaling[6]=100
mission_scaling[7]=100
mission_scaling[8]=100
mission_scaling[9]=100
mission_scaling[10]=100
mission_scaling[11]=100
mission_scaling[12]=100
mission_scaling[13]=100
mission_scaling[14]=100
mission_scaling[15]=100
ammo_reductions[0]=(Type="",Percent=0)
ammo_reductions[1]=(Type="",Percent=0)
ammo_reductions[2]=(Type="",Percent=0)
ammo_reductions[3]=(Type="",Percent=0)
ammo_reductions[4]=(Type="",Percent=0)
ammo_reductions[5]=(Type="",Percent=0)
ammo_reductions[6]=(Type="",Percent=0)
ammo_reductions[7]=(Type="",Percent=0)
ammo_reductions[8]=(Type="",Percent=0)
ammo_reductions[9]=(Type="",Percent=0)
ammo_reductions[10]=(Type="",Percent=0)
ammo_reductions[11]=(Type="",Percent=0)
ammo_reductions[12]=(Type="",Percent=0)
ammo_reductions[13]=(Type="",Percent=0)
ammo_reductions[14]=(Type="",Percent=0)
ammo_reductions[15]=(Type="",Percent=0)
reduce_items[0]=(Type="",Percent=0)
reduce_items[1]=(Type="",Percent=0)
reduce_items[2]=(Type="",Percent=0)
reduce_items[3]=(Type="",Percent=0)
reduce_items[4]=(Type="",Percent=0)
reduce_items[5]=(Type="",Percent=0)
reduce_items[6]=(Type="",Percent=0)
reduce_items[7]=(Type="",Percent=0)
reduce_items[8]=(Type="",Percent=0)
reduce_items[9]=(Type="",Percent=0)
reduce_items[10]=(Type="",Percent=0)
reduce_items[11]=(Type="",Percent=0)
reduce_items[12]=(Type="",Percent=0)
reduce_items[13]=(Type="",Percent=0)
reduce_items[14]=(Type="",Percent=0)
reduce_items[15]=(Type="",Percent=0)
max_copies[0]=(Type="",Percent=0)
max_copies[1]=(Type="",Percent=0)
max_copies[2]=(Type="",Percent=0)
max_copies[3]=(Type="",Percent=0)
max_copies[4]=(Type="",Percent=0)
max_copies[5]=(Type="",Percent=0)
max_copies[6]=(Type="",Percent=0)
max_copies[7]=(Type="",Percent=0)
max_copies[8]=(Type="",Percent=0)
max_copies[9]=(Type="",Percent=0)
max_copies[10]=(Type="",Percent=0)
max_copies[11]=(Type="",Percent=0)
max_copies[12]=(Type="",Percent=0)
max_copies[13]=(Type="",Percent=0)
max_copies[14]=(Type="",Percent=0)
max_copies[15]=(Type="",Percent=0)
max_ammo[0]=(Type="",Percent=0)
max_ammo[1]=(Type="",Percent=0)
max_ammo[2]=(Type="",Percent=0)
max_ammo[3]=(Type="",Percent=0)
max_ammo[4]=(Type="",Percent=0)
max_ammo[5]=(Type="",Percent=0)
max_ammo[6]=(Type="",Percent=0)
max_ammo[7]=(Type="",Percent=0)
max_ammo[8]=(Type="",Percent=0)
max_ammo[9]=(Type="",Percent=0)
max_ammo[10]=(Type="",Percent=0)
max_ammo[11]=(Type="",Percent=0)
max_ammo[12]=(Type="",Percent=0)
max_ammo[13]=(Type="",Percent=0)
max_ammo[14]=(Type="",Percent=0)
max_ammo[15]=(Type="",Percent=0)
config_version=10404

[DeusEx.DXRNames]
config_version=10404

[DeusEx.DXRFixup]
DecorationsOverwrites[0]=(Type="CrateUnbreakableLarge",bInvincible=False,HitPoints=2000,minDamageThreshold=0,bFlammable=False,Flammability=30.000000,bExplosive=False,explosionDamage=100,explosionRadius=768.000000,bPushable=True)
DecorationsOverwrites[1]=(Type="BarrelFire",bInvincible=False,HitPoints=50,minDamageThreshold=0,bFlammable=False,Flammability=30.000000,bExplosive=False,explosionDamage=100,explosionRadius=768.000000,bPushable=True)
DecorationsOverwrites[2]=(Type="Van",bInvincible=False,HitPoints=500,minDamageThreshold=0,bFlammable=False,Flammability=30.000000,bExplosive=False,explosionDamage=100,explosionRadius=768.000000,bPushable=False)
DecorationsOverwrites[3]=(Type="",bInvincible=False,HitPoints=0,minDamageThreshold=0,bFlammable=False,Flammability=0.000000,bExplosive=False,explosionDamage=0,explosionRadius=0.000000,bPushable=False)
DecorationsOverwrites[4]=(Type="",bInvincible=False,HitPoints=0,minDamageThreshold=0,bFlammable=False,Flammability=0.000000,bExplosive=False,explosionDamage=0,explosionRadius=0.000000,bPushable=False)
DecorationsOverwrites[5]=(Type="",bInvincible=False,HitPoints=0,minDamageThreshold=0,bFlammable=False,Flammability=0.000000,bExplosive=False,explosionDamage=0,explosionRadius=0.000000,bPushable=False)
DecorationsOverwrites[6]=(Type="",bInvincible=False,HitPoints=0,minDamageThreshold=0,bFlammable=False,Flammability=0.000000,bExplosive=False,explosionDamage=0,explosionRadius=0.000000,bPushable=False)
DecorationsOverwrites[7]=(Type="",bInvincible=False,HitPoints=0,minDamageThreshold=0,bFlammable=False,Flammability=0.000000,bExplosive=False,explosionDamage=0,explosionRadius=0.000000,bPushable=False)
DecorationsOverwrites[8]=(Type="",bInvincible=False,HitPoints=0,minDamageThreshold=0,bFlammable=False,Flammability=0.000000,bExplosive=False,explosionDamage=0,explosionRadius=0.000000,bPushable=False)
DecorationsOverwrites[9]=(Type="",bInvincible=False,HitPoints=0,minDamageThreshold=0,bFlammable=False,Flammability=0.000000,bExplosive=False,explosionDamage=0,explosionRadius=0.000000,bPushable=False)
DecorationsOverwrites[10]=(Type="",bInvincible=False,HitPoints=0,minDamageThreshold=0,bFlammable=False,Flammability=0.000000,bExplosive=False,explosionDamage=0,explosionRadius=0.000000,bPushable=False)
DecorationsOverwrites[11]=(Type="",bInvincible=False,HitPoints=0,minDamageThreshold=0,bFlammable=False,Flammability=0.000000,bExplosive=False,explosionDamage=0,explosionRadius=0.000000,bPushable=False)
DecorationsOverwrites[12]=(Type="",bInvincible=False,HitPoints=0,minDamageThreshold=0,bFlammable=False,Flammability=0.000000,bExplosive=False,explosionDamage=0,explosionRadius=0.000000,bPushable=False)
DecorationsOverwrites[13]=(Type="",bInvincible=False,HitPoints=0,minDamageThreshold=0,bFlammable=False,Flammability=0.000000,bExplosive=False,explosionDamage=0,explosionRadius=0.000000,bPushable=False)
DecorationsOverwrites[14]=(Type="",bInvincible=False,HitPoints=0,minDamageThreshold=0,bFlammable=False,Flammability=0.000000,bExplosive=False,explosionDamage=0,explosionRadius=0.000000,bPushable=False)
DecorationsOverwrites[15]=(Type="",bInvincible=False,HitPoints=0,minDamageThreshold=0,bFlammable=False,Flammability=0.000000,bExplosive=False,explosionDamage=0,explosionRadius=0.000000,bPushable=False)
config_version=10404

[DeusEx.DXRAutosave]
save_delay=1.500000
config_version=10404

[DeusEx.DXRMemes]
config_version=10404

[DeusEx.DXREntranceRando]
BannedConnections[0]=(map_a="02_NYC_BATTERYPARK",map_b="02_NYC_UNDERGROUND")
BannedConnections[1]=(map_a="02_NYC_BATTERYPARK",map_b="02_NYC_WAREHOUSE")
BannedConnections[2]=(map_a="",map_b="")
BannedConnections[3]=(map_a="",map_b="")
BannedConnections[4]=(map_a="",map_b="")
BannedConnections[5]=(map_a="",map_b="")
BannedConnections[6]=(map_a="",map_b="")
BannedConnections[7]=(map_a="",map_b="")
BannedConnections[8]=(map_a="",map_b="")
BannedConnections[9]=(map_a="",map_b="")
BannedConnections[10]=(map_a="",map_b="")
BannedConnections[11]=(map_a="",map_b="")
BannedConnections[12]=(map_a="",map_b="")
BannedConnections[13]=(map_a="",map_b="")
BannedConnections[14]=(map_a="",map_b="")
BannedConnections[15]=(map_a="",map_b="")
BannedConnections[16]=(map_a="",map_b="")
BannedConnections[17]=(map_a="",map_b="")
BannedConnections[18]=(map_a="",map_b="")
BannedConnections[19]=(map_a="",map_b="")
BannedConnections[20]=(map_a="",map_b="")
BannedConnections[21]=(map_a="",map_b="")
BannedConnections[22]=(map_a="",map_b="")
BannedConnections[23]=(map_a="",map_b="")
BannedConnections[24]=(map_a="",map_b="")
BannedConnections[25]=(map_a="",map_b="")
BannedConnections[26]=(map_a="",map_b="")
BannedConnections[27]=(map_a="",map_b="")
BannedConnections[28]=(map_a="",map_b="")
BannedConnections[29]=(map_a="",map_b="")
BannedConnections[30]=(map_a="",map_b="")
BannedConnections[31]=(map_a="",map_b="")
dead_ends[0]=03_NYC_AIRFIELDHELIBASE#FROMOCEAN
dead_ends[1]=
dead_ends[2]=
dead_ends[3]=
dead_ends[4]=
dead_ends[5]=
dead_ends[6]=
dead_ends[7]=
dead_ends[8]=
dead_ends[9]=
dead_ends[10]=
dead_ends[11]=
dead_ends[12]=
dead_ends[13]=
dead_ends[14]=
dead_ends[15]=
dead_ends[16]=
dead_ends[17]=
dead_ends[18]=
dead_ends[19]=
dead_ends[20]=
dead_ends[21]=
dead_ends[22]=
dead_ends[23]=
dead_ends[24]=
dead_ends[25]=
dead_ends[26]=
dead_ends[27]=
dead_ends[28]=
dead_ends[29]=
dead_ends[30]=
dead_ends[31]=
min_connections_selfconnect=999
config_version=10404

[DeusEx.DXRHordeMode]
time_between_waves=65
time_before_damage=180
damage_timer=10
time_before_teleport_enemies=3
popin_dist=1800.000000
skill_points_award=2500
early_end_wave_timer=240
early_end_wave_enemies=5
items_per_wave=25
difficulty_per_wave=1.500000
difficulty_first_wave=2.000000
wine_bottles_per_enemy=2
default_orders=Attacking
default_order_tag=None
map_name=11_PARIS_CATHEDRAL
remove_objects[0]=MapExit
remove_objects[1]=ScriptedPawn
remove_objects[2]=DataLinkTrigger
remove_objects[3]=MapExit
remove_objects[4]=Teleporter
remove_objects[5]=SecurityCamera
remove_objects[6]=AutoTurret
remove_objects[7]=None
remove_objects[8]=None
remove_objects[9]=None
remove_objects[10]=None
remove_objects[11]=None
unlock_doors[0]=DeusExMover19
unlock_doors[1]=None
unlock_doors[2]=None
unlock_doors[3]=None
unlock_doors[4]=None
unlock_doors[5]=None
unlock_doors[6]=None
unlock_doors[7]=None
lock_doors[0]=BreakableGlass0
lock_doors[1]=BreakableGlass1
lock_doors[2]=BreakableGlass2
lock_doors[3]=BreakableGlass3
lock_doors[4]=DeusExMover8
lock_doors[5]=DeusExMover9
lock_doors[6]=DeusExMover17
lock_doors[7]=None
starting_location=(X=-3811.785156,Y=2170.053223,Z=-774.903442)
enemies[0]=(Type="Terrorist",Difficulty=1.000000,minWave=1,maxWave=99999,chance=10)
enemies[1]=(Type="UNATCOTroop",Difficulty=1.000000,minWave=1,maxWave=99999,chance=10)
enemies[2]=(Type="ThugMale",Difficulty=1.000000,minWave=1,maxWave=99999,chance=10)
enemies[3]=(Type="ThugMale2",Difficulty=1.000000,minWave=1,maxWave=99999,chance=10)
enemies[4]=(Type="ThugMale3",Difficulty=1.000000,minWave=1,maxWave=99999,chance=10)
enemies[5]=(Type="MJ12Commando",Difficulty=2.500000,minWave=3,maxWave=99999,chance=5)
enemies[6]=(Type="MJ12Troop",Difficulty=2.000000,minWave=2,maxWave=99999,chance=5)
enemies[7]=(Type="MIB",Difficulty=2.000000,minWave=4,maxWave=99999,chance=2)
enemies[8]=(Type="SpiderBot2",Difficulty=2.500000,minWave=5,maxWave=99999,chance=2)
enemies[9]=(Type="MilitaryBot",Difficulty=5.000000,minWave=10,maxWave=99999,chance=1)
enemies[10]=(Type="SecurityBot2",Difficulty=4.000000,minWave=7,maxWave=99999,chance=1)
enemies[11]=(Type="SecurityBot3",Difficulty=4.000000,minWave=7,maxWave=99999,chance=1)
enemies[12]=(Type="SecurityBot4",Difficulty=4.000000,minWave=7,maxWave=99999,chance=1)
enemies[13]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[14]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[15]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[16]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[17]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[18]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[19]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[20]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[21]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[22]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[23]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[24]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[25]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[26]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[27]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[28]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[29]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[30]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
enemies[31]=(Type="",Difficulty=1.000000,minWave=1,maxWave=99999,chance=0)
Items[0]=(Type="BioelectricCell",chance=6)
Items[1]=(Type="CrateExplosiveSmall",chance=9)
Items[2]=(Type="Barrel1",chance=10)
Items[3]=(Type="WeaponGasGrenade",chance=7)
Items[4]=(Type="WeaponLAM",chance=7)
Items[5]=(Type="WeaponEMPGrenade",chance=7)
Items[6]=(Type="WeaponNanoVirusGrenade",chance=7)
Items[7]=(Type="FireExtinguisher",chance=6)
Items[8]=(Type="Ammo10mm",chance=7)
Items[9]=(Type="Ammo762mm",chance=7)
Items[10]=(Type="AmmoShell",chance=7)
Items[11]=(Type="Ammo3006",chance=2)
Items[12]=(Type="AmmoRocket",chance=1)
Items[13]=(Type="AmmoDartPoison",chance=1)
Items[14]=(Type="AugmentationCannister",chance=5)
Items[15]=(Type="MedicalBot",chance=5)
Items[16]=(Type="MedKit",chance=3)
Items[17]=(Type="AugmentationUpgradeCannister",chance=3)
Items[18]=(Type="",chance=0)
Items[19]=(Type="",chance=0)
Items[20]=(Type="",chance=0)
Items[21]=(Type="",chance=0)
Items[22]=(Type="",chance=0)
Items[23]=(Type="",chance=0)
Items[24]=(Type="",chance=0)
Items[25]=(Type="",chance=0)
Items[26]=(Type="",chance=0)
Items[27]=(Type="",chance=0)
Items[28]=(Type="",chance=0)
Items[29]=(Type="",chance=0)
Items[30]=(Type="",chance=0)
Items[31]=(Type="",chance=0)
config_version=10404

[DeusEx.DXRKillBobPage]
BobPageClass=BobPage
minDistance=5000.000000
endgamemap=99_Endgame4.dx
config_version=10404

[DeusEx.DXREnemyRespawn]
dont_respawn[0]=None
dont_respawn[1]=None
dont_respawn[2]=None
dont_respawn[3]=None
dont_respawn[4]=None
dont_respawn[5]=None
dont_respawn[6]=None
dont_respawn[7]=None
config_version=10404

[DeusEx.DXRMenuSetupRando]
config_version=10404
num_rows=12
num_cols=4
col_width_even=140
col_width_odd=160
row_height=20
padding_width=20
padding_height=10
```