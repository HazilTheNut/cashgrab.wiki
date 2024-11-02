# Server Setup Information
Cash Grab Arena is set up similar to most standard Minecraft vanilla servers (see [Setting up a server](https://minecraft.wiki/w/Tutorials/Setting_up_a_server)). Behavior with modded vanilla-like servers (such as Bukkit, Spigot, etc.) is undefined and may require additional configuration beyond what is described here. Aside from that, below are some additional server setup information specific to running Cash Grab Arena.
## server.properties file
Below are some configurations important to Cash Grab Arena
| Parameter    | Recommended Value |
| --- | --- |
| `allow-flight` | false* |
| `allow-nether` | false |
| `difficulty` | normal |
| `enable-command-block` | true |
| `function-permission-level` | 2 |
| `gamemode` | adventure |
| `generate-structures` | false |
| `generator-settings` | `{"layers"\:[]}` |
| `hardcore` | false |
| `initial-enabled-packs` | `vanilla,file/cashgrab,file/cashgrab_ex,file/cgaw,file/cgada`** |
| `level-type` | `minecraft\:flat` |
| 'max-players` | 12*** |
| 'pvp` | true |

*Cash Grab Arena's grab mechanics may hold players in the air for longer than 5 seconds. This should not occur in normal play unless a player is grabbed multiple times in a row by a Titan Pull ability.

**This is the default configuration for Cash Grab Arena. If you add or remove datapacks for your custom configuration of the game, this list should match the contents of your datapacks folder.

***Performance issues may occur with large numbers of players on a single server.
## world/data folder
Whenever a player uses a map item (such as Bandage), the server generates a useless `map_<idx no>.dat` file that can waste a lot of disk space if not regularly cleaned out. These files can be safely deleted.