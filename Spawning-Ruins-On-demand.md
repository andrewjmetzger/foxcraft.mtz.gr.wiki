# TestRuin Quick Reference

## General Syntax

    /testruin TEMPLATE [COORDINATES] [ROTATION]

**TEMPLATE** (Required): Specify a template from the list below by using its full path, such as `ocean/lighthouse`.

**COORDINATES** (Optional): Specify a set of `X,Y,Z` coordinates

- This supports minecraft relative coordinates, and can be called by command blocks
- Also supports using an underscore (`_`) instead of a relative or absolute Y coordinate, which will let ruins find a suitable Y using its spawner algorithm for a given X,Z coordinate pair.

**ROTATION** (Optional): Specify a direction for the structure to face. Possible values:

- 0: No rotation
- 1: Face East
- 2: Face South 
- 3: Face West

## Templates

The following is a list of the default template names for use with the `/testruin [...]` command

**NOTE:** You must use the full name for the command to work, such as `/testruin optional/generic/SkyCastle`, not just `SkyCastle`.

* generic/AlchemistsDungeon
* generic/Altar
* generic/AncientFountain
* generic/Archway
* generic/ArrowTrapTomb
* generic/Barn-intact
* generic/CastleModified
* generic/CaveSpiderBurrow
* generic/EmeraldOreOutcrop
* generic/Floater
* generic/Mausoleum
* generic/Melonfield
* generic/MinersHut
* generic/MoaiHead
* generic/OreSpire
* generic/Outcrop
* generic/PirateShip
* generic/PumpkinField
* generic/RuinedSmallFountainDiagonal
* generic/SkeletonHeadStatue
* generic/StoneGrill
* generic/StoneHouseMruined
* generic/StonePillar
* generic/TinyFarmField
* generic/VolcanicVent
* generic/ZombieHut
* jungle/JungleThroneWood
* jungle/JungleTreePlatform
* jungle/JungleTreePlatform_edit
* obsolete/badlands/AlchemistsDungeon
* obsolete/badlands/BattleBasementEasy
* obsolete/badlands/BattleBasementHard
* obsolete/badlands/BattleBasementMedium
* obsolete/badlands/DwarfBase-mtn
* obsolete/badlands/FlamingSkullHouse
* obsolete/badlands/Gnomeworks
* obsolete/badlands/GoldWell
* obsolete/badlands/MobTower
* obsolete/badlands/Orthanc
* obsolete/badlands/Pit-big
* obsolete/badlands/Pit-med
* obsolete/badlands/Pit-small
* obsolete/badlands/TowerHard
* obsolete/badlands/VolcanicVent3_good
* obsolete/beach/LightHouse
* obsolete/desert/DesertBarrow
* obsolete/desert/DesertPanthenon
* obsolete/desert/DesertPanthenonRuined
* obsolete/desert/DesertSmallFort_Intact
* obsolete/desert/DesertSmallFort_Ruined
* obsolete/desert/DiamondWell
* obsolete/desert/LargeSandstoneHouse
* obsolete/desert/littlepyramid
* obsolete/desert/Monolith
* obsolete/desert/Obelisk
* obsolete/desert/Pyramid
* obsolete/desert/RuinedDryFountain
* obsolete/desert/RuinedSmallFountainDiagonal
* obsolete/desert/SandCastle
* obsolete/desert/SandSpire
* obsolete/desert/SandstoneBld1_Intact
* obsolete/desert/SandstoneBld1_Ruined
* obsolete/desert/SandstoneBld2_Intact
* obsolete/desert/SandstoneBld2_Ruined
* obsolete/desert/SandstoneBld3_Intact
* obsolete/desert/SandstoneBld3_Ruined
* obsolete/desert/SandstoneBld4_Intact
* obsolete/desert/SandstoneBld4_Ruined
* obsolete/desert/SandstoneBld5_Intact
* obsolete/desert/SandstoneBld5_Ruined
* obsolete/desert/SandstoneBld6_Intact
* obsolete/desert/SandstoneBld6_Ruined
* obsolete/desert/SandstoneHouse
* obsolete/desert/SandstoneHouse1_Intact
* obsolete/desert/SandstoneHouse1_Ruined
* obsolete/desert/SandstoneHouse2_Intact
* obsolete/desert/SandstoneHouse2_Ruined
* obsolete/desert/SandstoneHouse3_Intact
* obsolete/desert/SandstoneHouse3_Ruined
* obsolete/desert/SandstonePool_Intact
* obsolete/desert/SandstonePool_Ruined
* obsolete/desert/SandstoneRuin
* obsolete/desert/SandstoneStructure1_Intact
* obsolete/desert/SandstoneStructure1_Ruined
* obsolete/desert/SandstoneStructure2_Intact
* obsolete/desert/SandstoneStructure2_Ruined
* obsolete/desert/SandstoneVanillaL-Modified
* obsolete/desert/SandstoneVanillaS-Modified
* obsolete/desert/SandTrap
* obsolete/desert/Ziggurat
* obsolete/forest/SpiralTree
* obsolete/forest/TreeDungeon
* obsolete/forest/TreeHouse
* obsolete/frozenocean/TP_FishingShack
* obsolete/generic/Piston-CreeperRoom
* obsolete/generic/Piston-LavaTrap
* obsolete/generic/SmallWell
* obsolete/jungle/PyramidStone
* obsolete/ocean/BaloonHigh
* obsolete/ocean/BaloonLow
* obsolete/ocean/BaloonVeryLow
* obsolete/plains/Barn-ruined
* obsolete/plains/Barrow
* obsolete/plains/Beacon
* obsolete/plains/BlockHenge
* obsolete/plains/CastleModifiedRuined
* obsolete/plains/GateUnderGlass
* obsolete/plains/Gazebo
* obsolete/plains/GraveyardHaunted
* obsolete/plains/GuardHouse
* obsolete/plains/Guardian
* obsolete/plains/GuardianFull
* obsolete/plains/HutIntact
* obsolete/plains/HutRuined
* obsolete/plains/LargeStoneHouse
* obsolete/plains/LargeStoneHouseWBasement
* obsolete/plains/LargeStoneTwoStoryHouse
* obsolete/plains/OldFoundation
* obsolete/plains/PillarBase
* obsolete/plains/Piston-BunkerUnderground
* obsolete/plains/PortalShrine
* obsolete/plains/RuinedTripleFountain
* obsolete/plains/ShortTower
* obsolete/plains/SmallWell
* obsolete/plains/SpearStatue
* obsolete/plains/Sphere
* obsolete/plains/StoneHenge
* obsolete/plains/StoneHouse
* obsolete/plains/StoneHouseM
* obsolete/plains/StoneHouseMruined
* obsolete/plains/StoneHouse_Intact
* obsolete/plains/StoneHouse_Ruined
* obsolete/plains/TallTower
* obsolete/plains/Tower-edit
* obsolete/plains/Tower-ruined-short
* obsolete/plains/TowerEasy
* obsolete/plains/TowerMedium
* obsolete/plains/VanillaVillageChurch-p
* obsolete/plains/VanillaVillageChurch-r
* obsolete/plains/VanillaVillageCobble-p
* obsolete/plains/VanillaVillageCobbleHouse-r
* obsolete/plains/VanillaVillageEmpty-p
* obsolete/plains/VanillaVillageEmptyHouse-r
* obsolete/plains/VanillaVillageForge-p
* obsolete/plains/VanillaVillageForge-r
* obsolete/plains/VanillaVillageHut-p
* obsolete/plains/VanillaVillageHut-r
* obsolete/plains/VanillaVillageLadder-p
* obsolete/plains/VanillaVillageLibrary-p
* obsolete/plains/VanillaVillagePig-p
* obsolete/plains/VanillaVillageWell-p
* obsolete/plains/WatchtowerIntact
* obsolete/plains/WatchtowerRuined
* obsolete/plains/WaterTrapRoom
* obsolete/plains/WoodHouse2_Intact
* obsolete/plains/WoodHouse2_Ruined
* obsolete/plains/WoodHouse3_Intact
* obsolete/plains/WoodHouse3_Ruined
* obsolete/plains/WoodHouse_Intact
* obsolete/plains/WoodHouse_Ruined
* obsolete/river/BridgePilings-lg2
* obsolete/river/BridgePilings-sm2
* obsolete/river/BridgePilings-small
* obsolete/river/BridgePilings-small_river
* obsolete/river/BridgePilings2_river
* obsolete/sky/EnderStatueHigh
* obsolete/sky/EnderStatueLow
* obsolete/sky/EnderStatueMedHigh
* obsolete/sky/EnderStatueMedLow
* obsolete/snow forest/FrozenBush
* obsolete/snow forest/FrozenTree
* obsolete/snow forest/Igloo
* obsolete/snow forest/SnowCastle
* obsolete/snow forest/SnowCastleIce
* obsolete/snow forest/SnowCastleSpire
* obsolete/snow forest/SnowFarm
* obsolete/snow forest/SnowHenge
* obsolete/snow forest/SnowHouse1
* obsolete/snow forest/SnowHouse2
* obsolete/snow forest/SnowHouse3
* ocean/shipwreck
* ocean/SunkenShip-v2
* ocean/SunkenShip-v3
* optional/generic/CastleOcean
* optional/generic/SkyCastle
* optional/generic/UnderwaterBase
* optional/nether/DoomHouse
* optional/nether/DoomTower
* optional/nether/LargeNetherHouse
* optional/nether/NetherShrine
* optional/nether/Tower-nether


## More information

For more information, [consult the original mod README](https://github.com/AtomicStryker/atomicstrykers-minecraft-mods/blob/1.7.10/Ruins/resources/readme.txt).