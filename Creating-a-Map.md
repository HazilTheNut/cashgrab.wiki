## Overview
Below are some helpful tips and guidelines that outline a workflow useful for creating maps for Cash Grab Arena.

## Amulet Editor
[Amulet Editor](https://www.amuletmc.com/) is a very powerful tool for generating large, simple structures and exporting maps into a shareable .construction file. Amulet Editor is recommended to be used for creating maps for Cash Grab Arena.

## Map Design Guidelines
In Cash Grab Arena, maps are split up into various size categories designed for play with different ranges of player counts. The table below describes general sizing guidelines for these different sets of maps. Additionally, you should include padding blocks surrounding the expected play space of your map in case you need to dig out subareas in the map to resolve flaws in its design.
| Size Category | Recommended Player Count | Play Space Size (x,y,z) | Map Dimensions with Padding (x,y,z) |
| --- | --- | --- | --- |
| Small | 2-4 | 60 × 30 × 60 | 85 × 60 × 85 |
| Medium | 5-7 | 80 × 40 × 80 | 110 × 80 × 110 |
| Large | 8-10 | 100 × 50 × 100 | 130 × 100 × 130 |

Adding coin plates to maps is done by placing gold pressure plates in the map (no additional configuration is required).

In terms of map design, the following guidelines are recommended:
* A map should have 4 spawn points with one-way exits leading out of them. Optionally, spawn points may have multiple exits to mitigate spawn trapping.
* Aside from spawn points, you should generally avoid creating dead ends within the map.
* At full sprint, it should take about 5 seconds to travel from one coin plate to another.
* Classes with vertical mobility options are designed to ascend 10 meter walls or shorter. For better clarity and ease of use with these abilities, 9 meter high walls are recommended.
* Places within the map that are not intended play space but are otherwise accessible should be walled off with barrier blocks.
* The topmost ceiling of a map should be at least 2 meters thick.
* Some class abilities use `minecraft:air` as the allowed terrain for collision, so you should not use `minecraft:light` blocks.
* Use default Minecraft textures, shaders, and lighting settings while making the map.

## Mapmaker Class
A special selectable class exists in the `cashgrab` datapack intended for use with creating maps, called the "Mapmaker". This class is not accessible during normal play but can be enabled through editing the game's runtime configuration.

You can get the `cashgrab` datapack by downloading a release of Cash Grab Arena found here: https://github.com/HazilTheNut/cashgrab/releases

### Enabling and Selecting the Mapmaker
You can do the following to enable and select the Mapmaker:
1. Install the `cashgrab` datapack onto your local world by placing it in your `/world/datapacks` folder. Note: the `cashgrab` datapack will overwrite game rules and world spawn point data on your world.
2. Open `/world/datapacks/cashgrab/data/cashgrab/function/runtime_config.mcfunction` and set `DEVELOPER_MODE num` to 1.
3. Open the world in Minecraft and/or run `/reload`.
4. Run `/scoreboard players set @s activity_state 10`.
5. You should now be able to open your inventory and select the Mapmaker class.
6. Run `/scoreboard players set @s activity_state 20`.
7. The Mapmaker class should now be loaded.
8. To enable map destruction with the Shoot Fireball tools, run `/gamerule mobGriefing true`. Each time you run `/reload` you will need to reset this game rule.

### Mapmaker Tools
Mapmaker has the following tools:
* Your Toss ability toggles night vision and the Smoothing and Topsoil tools (the tools are enabled while you have night vision).
* While holding the Smoothing Tool and it is enabled, the class will apply a basic smoothing operation to the blocks around you. It will fill in holes with white concrete that you can replace via `/fill` commands.
* While holding the Topsoil Tool and it is enabled, the class will replace all blocks with air above them with grass blocks.
* You have two Shoot Fireball tools of different explosion strengths useful for digging out spaces.
* The Update Lighting tool is useful for forcing lighting updates if Amulet Editor miscalculates lighting.
* The Lock Blocks tool locks all openable blocks to prevent players from accessing their inventory.

### General Workflow
The general mapmaking process I follow is:
1. Create a massive box of solid terrain with the "Map Dimensions With Padding" size as described further above.
2. Use the Shoot Fireball tools of the Mapmaker class to dig out a large area.
3. Use the Smoothing Tool to a get a basic smoothing applied to the map.
4. By hand, I do additional smoothing and polishing of the terrain to create the desired rock formations of the map.
5. Afterwards, I build out the various structures within the map. I usually alternate between using Amulet to create basic structures and then adding detail in Minecraft.
6. Do several polish and presentation passes to make the map visually appealing.
7. Add in gold pressure plates where they make sense to be placed.
8. Build out spawn locations and their one-way exits.
9. Once complete, I export the map to a .construction file via Amulet.
