## **Configuration**

How to configure the UndeadNights Mod. Starting with version 1.0.0 the mod is configured with two separate config files:
* main config file (to configure the mod itself)
* horde config file (to configure the actual horde wave)

---

### Main Config

This section gives the locations where the main config files can be found.

${{\color{Goldenrod}\normalsize{\textsf{Fabric}}}}\$

The config file is ***stored per Minecraft installation / instance***: `minecraft/config/undeadnights.json5`  
exclusive on Fabric: you can install the mod "mod menu" and access the config screen


${{\color{Goldenrod}\normalsize{\textsf{NeoForge}}}}\$

The config file is stored ***per Minecraft installation / instance***: `minecraft/config/undeadnights-server.toml`


${{\color{Goldenrod}\normalsize{\textsf{Forge}}}}\$

The config file is stored ***per world***: `minecraft/saves/[NAME_OF_YOUR_WORLD]/serverconfig/undeadnights-server.toml`  
_Note:_ This is different from Fabric and NeoForge!

---
  
### Horde Config

This section describes how the actual horde waves are configured, meaning what mobs are in the waves. 
There are two variants how a horde wave can be configured. _Please note:_ only one variant can be active at the same time.  

The horde config is stored under: `minecraft/config/undeadnights_horde_mobs_config.json`  
(this location is the same for Fabric, NeoForge and Forge)

**Variant 1**

This variant works as follows: 
![horde_config_variant1](https://github.com/user-attachments/assets/7401c646-1e02-43d2-bea3-8fadf2cd0f54)

**Variant 2**
![horde_config_variant2](https://github.com/user-attachments/assets/e5ef3685-5dd3-4a4b-bd37-7f7f40367457)



