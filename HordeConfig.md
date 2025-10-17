This section describes how the actual horde waves are configured, meaning what mobs are in the waves. 
Starting with mod version ***1.0.0*** two variants can be used to configure the horde wave in a config file. With this new system you can add mobs to a horde as you like e.g. the mobId `minecraft:creeper` will work (even mobIds from other installed mods work).  
${{\color{Orange}\normalsize{\textsf{Please note:}}}}\$ only one variant can be active at the same time.  
 

The horde config is stored under: `minecraft/config/undeadnights_horde_mobs_config.json`  
(this location is the same for Fabric, NeoForge and Forge)

Changes with version 2.0.0: it is now possible to add custom target entities for the horde mobs. This is optional and can be left out.

<img width="317" height="176" alt="Bildschirmfoto vom 2025-10-17 08-12-58" src="https://github.com/user-attachments/assets/fcbccf78-4b9b-4081-9432-5afe4d0499e4" />



**Variant 1** (default)

This variant works as follows:
- you define the total size and the default horde mob ID for a wave
- under hordeMobs you can define additional mobs and a chance, that this mob will spawn instead of a default horde mob (Note: if the chance is set to 100, the default mob will always be replaced by that mob)
- even if horde mobs are replaced the max wave size will not be exceeded 
- note: extraSpawnInfo is only used by the demolition zombie (otherwise it is ignored)

Example config, with hints in red:
![horde_config_variant1](https://github.com/user-attachments/assets/e9e27c37-83c8-4a9d-b849-4bbe45f39cd3)

**Variant 2**

**Please note: with version 1.2.0 the syntax of variant 2 has changed**
(for the old style of variant 2 before 1.2.0 scroll down)


This variant works as follows:
- you can specify different hordes
- you specify all the mobs you want each horde wave in separate entries
- each mob entry has a countMin and countMax field, this defines the range of how many mobs of this entry will spawn (when min and max are the same exactly that amount will spawn)
- note: extraSpawnInfo is only used by the demolition zombie (otherwise it is ignored)

Example config, with hints in red (mod **version 1.2.0 or above**):
![horde_config_variant2_v1 3](https://github.com/user-attachments/assets/f538cf11-d489-4d37-99ff-f12ad1f69d6f)



***

### _Old style (mod version below 1.2.0)_

This variant works as follows:
- you specify all the mobs you want in your horde wave in separate entries
- each mob entry has a countMin and countMax field, this defines the range of how many mobs of this entry will spawn (when min and max are the same exactly that amount will spawn)
- note: extraSpawnInfo is only used by the demolition zombie (otherwise it is ignored)

Example config, with hints in red (below mod version 1.2.0):
![horde_config_variant2](https://github.com/user-attachments/assets/e5ef3685-5dd3-4a4b-bd37-7f7f40367457)



