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

The following is a list of available template names for use with the `/testruin [...]` command

**NOTE:** You must use the full name for the command to work, such as `/testruin optional/generic/SkyCastle`, not just `SkyCastle`.

* beach/JG_BeachHouse_CB_1v7v10
* beach/JG_Boathouse_1v7v10
* beach/JG_Dock_Beach_1v7v10
* beach/JG_SandCastle_Small_1v7v10
* beach/JG_SandCastle_Tiny_1v7v10
* beach/JG_Shipwreck_Small_1v7v10
* beach/JG_XMarksTheSpot_1v7v10
* beach/K10_Lighthouse_CB_1v7v10
* birch forest/JG_BirchWatchtower_1v7v10
* birch forest/JG_Tree_GiantBirch_1v7v10
* birch forest/JG_WaterDungeonTemple_CB_Seed_1v7v10
* cold taiga/JG_Chalet_Haunted_CB_1v7v10
* cold taiga/JG_IceGuardTower1_CB_1v7v10
* cold taiga/JG_IceGuardTower2_CB_1v7v10
* cold taiga/JG_Igloo_NOCB_1v7v10
* cold taiga/JG_MiniIceDungeon_1v7v10
* cold taiga/JG_SnowBombCave_CB_1v7v10
* cold taiga/JG_Snowman_1v7v10
* cold taiga/JG_SnowTower_CB_Seed_1v7v10
* cold taiga/JG_Sphere_Ice_31_1v7v10
* deep ocean/JG_SunkenDungeon_CB_Seed_1v7v10
* deep ocean/JG_SunkenTower_CB_Seed_1v7v10
* desert/JG_AnkhMonument_1v7v10-p
* desert/JG_AnkhMonument_1v7v10-r
* desert/JG_BuriedPyramid_1v7v10
* desert/JG_ConjurerDungeonDesert_CB_1v7v10-r
* desert/JG_DesertFirePitHut_1v7v10-r
* desert/JG_DesertFirePitHut_1v7v10
* desert/JG_DesertTent_1v7v10
* desert/JG_DesertVillageDungeon_CB_1v7v10
* desert/JG_Desert_Oasis_1v7v10
* desert/JG_GazeboDoomDesert_1v7v10
* desert/JG_GuardianLion_1v7v10
* desert/JG_MerchantTent_CB_1v7v10
* desert/JG_NomadPavilion_1v7v10-r
* desert/JG_NomadPavilion_CB_1v7v10-p
* desert/JG_Obelisk_Sandstone_1v7v10-p
* desert/JG_Obelisk_Sandstone_1v7v10-r
* desert/JG_SandstoneDungeon_CB_Seed_1v7v10
* desert/JG_SandstoneThroneStatue_1v7v10
* desert/JG_Shrine_Anubis_1v7v10
* desert/JG_Shrine_Anubis_1v7v10_alt
* desert/JG_Sphinx_Great_CB_1v7v10
* desert/JG_TentRuin_1v7v10
* desert/JG_Wagon_Caravan_Desert_CB_1v7v10-r
* desert/JG_WellOfSouls_CB_1v7v10
* extreme hills/JG_BuriedDungeon_CB_Seed_1v7v10
* extreme hills/JG_BuriedFeature_CB_Seed_1v7v10
* extreme hills/JG_Cave_Crystal_1v7v10
* extreme hills/JG_Cave_LavaHollow_1v7v10
* extreme hills/JG_Cave_WaterHollow_1v7v10
* extreme hills/JG_Gargoyle_Stone_1v7v10
* extreme hills/JG_HighwayRuin_1v7v10
* extreme hills/JG_InventorWorkshop_CB_1v7v10
* extreme hills/JG_IronGolem_1v7v10
* extreme hills/JG_IronSmeltery_CB_1v7v10
* extreme hills/JG_MageTower01_CB_1v7v10
* extreme hills/JG_MineRollerCoaster_1v7v10
* extreme hills/JG_MineshaftSpiders_1v7v10
* extreme hills/JG_MineTower_CB_1v7v10
* extreme hills/JG_ObsidianGeode_1v7v10
* extreme hills/JG_SkyQuartzShrine_1v7v10
* extreme hills/JG_SkyShrineQuartz_1v7v10
* extreme hills/JG_SkyTower_DarkCrystal_CB_Seed_1v7v10
* extreme hills/JG_TempleDungeon_CB_1v7v10
* extreme hills/JG_TestMiniDungeon_1v7v10
* extreme hills/JG_Vault_Statues_1v7v10
* forest/JG_CastleWallRuin
* forest/JG_ConjurerDungeon_CB_1v7v10-r
* forest/JG_ConjurerTower_CB_1v7v10
* forest/JG_FairyRing_1v7v10
* forest/JG_ForestPool_1v7v10
* forest/JG_GazeboDoom_1v7v10
* forest/JG_HauntedHouse_CB_1v7v10
* forest/JG_HauntedManor_CB_1v7v10
* forest/JG_HauntedTownhouse_CB_1v7v10
* forest/JG_HeadlessHorseman_CB_1v7v10
* forest/JG_HuntingLodge_1v7v10
* forest/JG_LogCabin_1v7v10-r
* forest/JG_LogCabin_CB_1v7v10-p
* forest/JG_MenhirAltar_1v7v10
* forest/JG_NinjaHouse_CB_1v7v10
* forest/JG_ObsidianDungeonRuin_CB_Seed_1v7v10
* forest/JG_SmallQuartzShrine_1v7v10
* forest/JG_StoneGazebo_1v7v10
* forest/JG_Tree_Chandelier_1v7v10
* forest/JG_Tree_GnarledOak_1v7v10
* forest/JG_UndeadBarn_CB_1v7v10
* forest/JG_Wagon_Caravan_1v7v10-p
* forest/JG_Wagon_Caravan_1v7v10-r
* forest/JG_Watchtower_1v7v10-r
* forest/JG_Watchtower_1v7v10
* forest/JG_WizardTower1_CB_1v7v10
* forest/JG_WizardTower2_1v7v10
* forest/JG_WizardTower3_CB_1v7v10
* forest/JG_WizardTower4_CB_1v7v10
* forest/JG_WoodlandCottage_1v7v10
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
* hell/JG_Gargoyle_Obsidian_1v7v10
* hell/JG_NetherCeilingTower_1v7v10
* hell/JG_NetherDungeon_CB_Seed_1v7v10
* hell/JG_NetherFeature_CB_Seed_1v7v10
* hell/JG_Sphere_Nether_Lava_NOCB_1v7v10
* hell/JG_SpiritCage_CB_1v7v10
* hell/JG_StairwayToHeck_1v7v10
* hell/JG_Tower_CrazyVillage_1v7v10
* jungle/JG_GatorIdol_1v7v10
* jungle/JG_GiantBeanstalk_CB_1v7v10
* jungle/JG_JungleColumn_1v7v10
* jungle/JG_JungleFeature_CB_Seed_1v7v10
* jungle/JG_JungleTempleWell_1v7v10
* jungle/JG_JungleTreeStand_1v7v10
* jungle/JG_JungleWallRuin1_1v7v10
* jungle/JG_JungleWallRuin2_1v7v10
* jungle/JG_JungleZiggurat2_1v7v10
* jungle/JG_JungleZiggurat_1v7v10
* jungle/JG_WarningSign_1v7v10
* jungle/JungleThroneWood
* jungle/JungleTreePlatform
* jungle/JungleTreePlatform_edit
* mesa/JG_ClayDungeon_1v7v10
* mesa/JG_ClayHouse_1v7v10
* mesa/JG_GenDungeon5x5_CB_Seed_1v7v10
* mesa/JG_MesaHouse_1v7v10
* mushroomisland/JG_GiantMushroom_Lookout_1v7v10
* mushroomisland/JG_GiantMushroom_Squat_1v7v10
* mushroomisland/JG_GiantMushroom_Taller_1v7v10
* mushroomisland/JG_MushroomHut_1v7v10-p
* mushroomisland/JG_MushroomHut_1v7v10-r
* mushroomisland/JG_MushroomTownhouse_CB_1v7v10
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
* ocean/JG_AirshipBlue_1v7v10
* ocean/JG_Anchor_Stone_1v7v10
* ocean/JG_CreeperBoat_CB_1v7v10
* ocean/JG_DesertIsland_1v7v10
* ocean/JG_DragonSkull_1v7v10
* ocean/JG_FishBones_Quartz_1v7v10
* ocean/JG_FishermanBoat_CB_1v7v10
* ocean/JG_FishingBoat_CB_1v7v10
* ocean/JG_GiantClam_1v7v10
* ocean/JG_LifeRaft_1v7v10
* ocean/JG_Lighthouse_Island_CB_1v7v10
* ocean/JG_QuartzColumns_1v7v10
* ocean/JG_SailingShip_CB_1v7v10
* ocean/JG_ShipwreckRibs_1v7v10
* ocean/JG_SkeletonBoat_CB_1v7v10
* ocean/JG_Sphere_OceanFloor_31_NOCB_1v7v10
* ocean/JG_SquidBomb_CB_1v7v10
* ocean/JG_SunkenKelp_1_1v7v10
* ocean/JG_SunkenKelp_2_1v7v10
* ocean/JG_SunkenQuartzShrine_1v7v10
* ocean/JG_SunkenShipHaunted_1v7v10
* ocean/JG_SunkenTreasure1_1v7v10
* ocean/JG_SunkenTreasure2_1v7v10
* ocean/JG_TestSunkenDungeon_1v7v10
* ocean/JG_Tree_Chandelier_Sky_Ocean_1v7v10
* ocean/JG_UndeadPirateShip_CB_1v7v10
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
* plains/J10_ShopVillageWell_CB_Seed_1v7v10
* plains/JG_AbandonedVillagePlot_1v7v10
* plains/JG_BRD_CB_Seed_1v7v10
* plains/JG_Campsite_Haunted_1v7v10
* plains/JG_ClayPocket_1v7v10
* plains/JG_Crater_Meteor_CB_1v7v10
* plains/JG_CursedVillageWell_CB_Seed_1v7v10
* plains/JG_FoundationWoodHouse_1v7v10
* plains/JG_GolemTower_CB_1v7v10
* plains/JG_HorseBarn_CB_1v7v10
* plains/JG_MelonPatch_1v7v10
* plains/JG_MenhirFountain_1v7v10
* plains/JG_MushroomGarden_1v7v10
* plains/JG_PumpkinPatch_1v7v10
* plains/JG_QuartzPortalTemple_CB_Seed_1v7v10
* plains/JG_RaisedRailroadRuin_1v7v10
* plains/JG_SheepBarn_1v7v10-p
* plains/JG_SheepBarn_1v7v10-r
* plains/JG_Shrine_StainedGlass_1v7v10-p
* plains/JG_Shrine_StainedGlass_1v7v10-r
* plains/JG_SkullVineChamber_peaceful_1v7v10
* plains/JG_Sphere_Cave_31_1v7v10
* plains/JG_Sphere_Crater_31_1v7v10
* plains/JG_Sphere_Glass_31_1v7v10
* plains/JG_StainedGlassChamber_peaceful_1v7v10
* plains/JG_Statue_Quartz_1v7v10
* plains/JG_Townhouse_Trapped_1v7v10-p
* plains/JG_Townhouse_Trapped_1v7v10-r
* plains/JG_TravelersInn_1v7v10-r
* plains/JG_TravelersInn_CB_1v7v10
* plains/JG_Tree_Chandelier_Sky_1v7v10
* plains/JG_VaultEntrance_CB_Seed_1v7v10
* plains/JG_VillageChurchFancy_Spiders_1v7v10
* plains/JG_VillageMiniPlains_CB_1v7v10
* plains/JG_WagonBandit_CB_1v7v10
* plains/JG_WagonCovered_Trapped_1v7v10
* plains/JG_Wagon_PlainsCaravan_1v7v10-p
* plains/JG_Wagon_PlainsCaravan_1v7v10-r
* plains/JG_WalledGarden_Quartz_1v7v10
* plains/JG_WarTower1Base_CB_Seed_1v7v10
* plains/JG_Well_Small_1v7v10
* plains/JG_Well_Small_Treasure_1v7v10
* plains/JG_Windmill_Spiders_1v7v10-r
* plains/JG_Windmill_Spiders_1v7v10
* plains/K10_FernCottage_peaceful_NOCB_1v7v10
* plains/K10_Fountain01_1v7v10
* plains/K10_Fountain02_1v7v10
* plains/K10_Fountain03_1v7v10
* plains/K10_Gazebo_1v7v10
* plains/K10_Town_CB_Seed_1v7v10
* river/JG_Dock_1v7v10
* river/JG_FishermanShack_CB_1v7v10
* river/JG_Millhouse_Large_Haunted_1v7v10
* river/JG_PigBoat_CB_1v7v10
* savanna/JG_BaobabTree_1v7v10
* savanna/JG_BaobabTree_Lookout_1v7v10
* savanna/JG_SavannaHut_1v7v10-p
* savanna/JG_SavannaHut_1v7v10-r
* savanna/JG_SavannaStatue_1v7v10
* savanna/JG_ShepherdShack_CB_1v7v10
* savanna/JG_Watchtower_Acacia_peaceful_1v7v10-r
* savanna/JG_Watchtower_Acacia_peaceful_1v7v10
* savanna/JG_Well_Savanna_1v7v10
* savanna/JG_Well_Savanna_Treasure_1v7v10
* swampland/JG_BoglightLair_CB_1v7v10
* swampland/JG_DeadRoots_1v7v10
* swampland/JG_DeadTree_1v7v10
* swampland/JG_FortuneTellerWagon_CB_1v7v10
* swampland/JG_MossyBoulder_1v7v10
* swampland/JG_NecromancerHut_CB_1v7v10
* swampland/JG_NightmareDungeon_CB_1v7v10
* swampland/JG_SalvagerShack_CB_1v7v10
* swampland/JG_ShrineEvil_CB_1v7v10
* swampland/JG_SkullIsland_Stone_1v7v10
* swampland/JG_WillOWisp_CB_1v7v10
* swampland/JG_WitchHut_1v7v10-r
* swampland/JG_WitchHut_CB_1v7v10
* swampland/JG_ZigguratIsland_CB_1v7v10
* taiga/JG_Tree_GiantSpruce_1v7v10


*The list above was automatically generated using PowerShell. To regenerate this list for your own installation, use the following code:*
    (Get-ChildItem -Recurse -File -Path $env:APPDATA\.minecraft\mods\resources\ruins -Include "*.tml" | Where {$_.FullName -notlike "*templateparser*"} | Resolve-Path -Relative) | ForEach-Object {$_ -replace "\.\\ruins\\","" -replace "\\","/" -replace "\.tml",""}



## More information

For more information, [consult the original mod README](https://github.com/AtomicStryker/atomicstrykers-minecraft-mods/blob/1.7.10/Ruins/resources/readme.txt).