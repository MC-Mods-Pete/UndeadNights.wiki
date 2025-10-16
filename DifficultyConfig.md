## Overview

This section describes how the difficulty system can be configured, which was added starting with mod version _**2.0.0**_. With this new system the difficulty can be changed/increased with progressing game time. 

The difficulty config is stored under: _minecraft/config/undeadnights_difficulty_config.json_
(this location is the same for Fabric, NeoForge and Forge)

_**Note:** which the addition of the difficulty system, several config options have been moved from the MainConfig to the new DifficultyConfig. Please recheck all config files, when upgrading to the new version._

## Difficulty Config explained

Below the default difficulty config is explained in detail. Scroll down for the default difficulty config (how it is first generated).

The config consists of two main sections:
* dynamic scaling for horde mobs (disabled by default)
* an array of difficulty levels (only one level defined by default)

### Dynamic Scaling

With the first section "dynamic scaling" 4 attributes (health, damage, speed and armor) of the horde mobs can be influenced/increased. Either by the amount of players on the server / in the game or increased always after a certain amount of days. A max value for the 4 attributes can also be defined.

Example: "healthScalePerPlayer": 0.05 and 5 Players on the server = 0.05 * 4 (one player is the base value) = 0.20 -> all newly spawned horde mobs get a 20% health boost.

### Difficulty Levels

The second section defines an array with the different "difficulty levels", each array entry can have several of the following subsections:
* settings that define when to switch to that level
* difficultySettingsHordeNights
* difficultySettingsHordeMobs
* difficultySettingsHordes
* difficultySettingsLureEffect

### Default difficulty config
```
{
  "dynamicScaling": {
    "dynamicScalingEnabled": false,
    "healthScalePerPlayer": 0.05,
    "damageScalePerPlayer": 0.05,
    "speedScalePerPlayer": 0.0,
    "armorScalePerPlayer": 0.0,
    "daysBetweenScaleIncreases": 10.0,
    "daysHealthScaleIncrease": 0.05,
    "daysDamageScaleIncrease": 0.05,
    "daysSpeedScaleIncrease": 0.0,
    "daysArmorScaleIncrease": 0.0,
    "maxHealthScale": 2.0,
    "maxDamageScale": 2.0,
    "maxSpeedScale": 2.0,
    "maxArmorScale": 2.0
  },
  "difficultyLevels": [
    {
      "difficultyName": "Level 1",
      "minStartDay": 0,
      "maxStartDay": 0,
      "chanceForDifficultyLevelSwitch": 100,
      "difficultySettingsHordeNights": {
        "daysBetweenHordeNights": 5,
        "chanceForHordeNight": 100,
        "spawnAdditionalWaves": true,
        "cooldownBetweenWaves": 45,
        "chanceForAdditionalWave": 7
      },
      "difficultySettingsHordeMobs": {
        "updateHordeMobAttributes": false,
        "updateAttributesOfThirdPartyMobs": false,
        "healthAttributeScaleFactor": 1.0,
        "damageAttributeScaleFactor": 1.0,
        "speedAttributeScaleFactor": 1.0,
        "armorAttributeScaleFactor": 1.0,
        "hordeZombiesBurnInTheSun": false,
        "vanillaZombiesBurnInTheSun": true,
        "hordeZombiesAreFasterOnWater": false,
        "hordeMobsCanClimbEachOther": true,
        "blockBreaking": false,
        "blockBreakingTier": 1
      },
      "difficultySettingsHordes": {
        "hordeSizeScaleFactor": 1.0,
        "enableRandomHordes": false,
        "chanceForRandomHorde": 15,
        "hordeSelectionMode": "sequential",
        "listOfPossibleHordes": [
          1
        ]
      },
      "difficultySettingsLureEffect": {
        "enableLureHordeEffect": true,
        "nonHordeZombiesCanCauseLureHordeEffect": true,
        "chanceForLureHordeEffect": 0.07,
        "durationForLureHordeEffect": 60,
        "lureHordeEffectSpawnsHorde": true,
        "chanceForLureEffectToSpawnHorde": 0.2
      }
    }
  ],
  "internalConfigVersion": 1
}
```
Conf