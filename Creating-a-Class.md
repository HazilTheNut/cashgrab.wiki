## Creating a Class
To add a new class to `cashgrab`, include a code snippet similar to below to the function in your datapack that a member of `#cashgrab:gt_load_post`:

```
data modify storage cashgrab:game_info classes append value {\
format:2,\
s_class_name:"Your Class",\
func_pmt_init:"<your datapack>:classes/your_class/pmt_<your class>_init",\
func_pmt_inv:"<your datapack>:classes/your_class/pmt_<your class>_inv",\
func_pmt_inv_ability_icon:"<your datapack>:classes/your_class/pmt_<your class>_inv_ability_icon",\
func_pmtl_tick:"<your datapack>:classes/your_class/pmtl_<your class>_tick",\
func_pmtl_use_ability:"<your datapack>:classes/your_class/pmtl_<your class>_use_ability",\
func_pmtl_end:"<your datapack>:classes/your_class/pmtl_<your class>_end",\
func_pmt_cts_icon:"<your datapack>:classes/your_class/pmt_<your class>_cts_inv_icon",\
func_pmtl_cts_tick:"<your datapack>:classes/your_class/pmtl_<your class>_cts_tick",\
func_pmt_score_kill:"<your datapack>:classes/your_class/pmt_<your class>_score_kill",\
trinket_default_hotbar_slot:-1,\
}
```
The members of the json object are as described below:
| Member | Type | Description |
| --- | --- | --- |
| `format` | Integer | Format number of the data structure |
| `s_class_name` | String | Name of the class |
| `func_pmt_init` | Function Pointer | Function that initializes the class |
| `func_pmt_inv` | Function Pointer | Function that populates player's inventory |
| `func_pmt_inv_ability_icon` | Function Pointer | Function that inserts the Toss ability icon into hotbar.4 |
| `func_pmtl_tick` | Function Pointer | Function to run every tick for the class during gameplay |
| `func_pmtl_use_ability` | Function Pointer | Function to run when activating the class's Toss ability |
| `func_pmtl_end` | Function Pointer | Function to run additional cleanup for the class not handled by the framework |
| `func_pmt_cts_icon` | Function Pointer | Function that inserts the CTS class icon into player inventory |
| `func_pmtl_cts_tick` | Function Pointer | Function to run every tick for the class during CTS |
| `func_pmt_score_kill` | Function Pointer | Function to run when player scores a kill |

More information on each function pointer is provided below.

### func_pmt_init
This function takes no arguments.

This function should do the following:
* Set pm owner's `ability_cfg_cd_ms` scoreboard value to be the cooldown length of their Toss ability, in milliseconds.
* Set pm owner's `ability_cfg_cd_charges_max` scoreboard value to be the maximum charge count of their Toss ability.
* Set pm owner's `ability_charges` to be their maximum Toss ability charge count.
* If the class uses a consumable event score (e.g. `evc_xpbottles` for using experience bottles), they should clear the event by setting the scoreboard value to 0.

Immediately before `func_pmt_init` is ran, the player's class variable scoreboard values (`cv_A`, `cv_B`, `cv_C`, `cv_D`, `cv_E`, `cv_F`, `cv_G`, `cv_H`) are all set to 0 and the player's potions effects are cleared. `func_pmt_init` may modify these scoreboard values and potions effects as needed by the class implementation.

You may define your own scoreboard objectives for variables used by the class if that would improve code clarity, though you will be responsible for initializing those variables and it is recommended that you reset those scoreboard values for the player when `func_pmt_end` is called (e.g. `scoreboard players reset @a[tag=t_pm_owner,limit=1] <objective>`).

### func_pmt_inv
This function takes no arguments.

This function should populate the player's inventory with the armor, weapons, and items they can use. In general, `cashgrab`'s approach to inventory management is that at any point, anything can run `cashgrab:util/pmt_inv_refresh` and the game can recreate the player's inventory based on the data it tracks of that player. The same approach should be used here if any parts of the inventory managed by the class can be dynamic (e.g. if you support placing an item in the player's offhand, running `func_pmt_inv` should insert the appropriate item in the player's offhand if it were there previously).

The player's boots should include the following data components (in general, the armor value should be 4+ and the speed bonus should be around 0.2):
```
minecraft:attribute_modifiers=[\
minecraft:unbreakable={show_in_tooltip:false},\
{type:"movement_speed",slot:"feet",id:"cashgrab:speed_bonus",amount:0.2,operation:"add_multiplied_base"},\
{type:"armor",slot:"feet",id:"cashgrab:boots_armor",amount:4,operation:"add_value"}\
]
```

All items that have durability should be given the `minecraft:unbreakable={show_in_tooltip:false}` data component.

### func_pmt_inv_ability_icon
This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `charges` | Integer | Number of charges to display |

This function should insert the icon for the class's Toss ability into hotbar.4 with a quantity equal to `charges`. Below can be used as a template to generate the icon item:
```
$item replace entity @a[tag=t_pm_owner,limit=1] hotbar.4 with minecraft:<item_id>[\
minecraft:item_name="[{\"color\":\"light_purple\",\"italic\":false,\"text\":\"(Toss)\"},{\"color\":\"white\",\"text\":\" <ability name>\"}]",\
minecraft:hide_additional_tooltip={},\
minecraft:lore=[\
"{\"color\":\"dark_gray\",\"italic\":true,\"text\":\"Toss any item to use.\"}",\
"{\"color\":\"gray\",\"italic\":false,\"text\":\"Insert description here\"}",\
"{\"color\":\"dark_gray\",\"italic\":false,\"text\":\"=====\"}",\
"[{\"color\":\"yellow\",\"italic\":false,\"text\":\"<cooldown, in secs>\"},{\"color\":\"gray\",\"italic\":false,\"text\":\" sec cooldown for \"},{\"color\":\"yellow\",\"italic\":false,\"text\":\"<max charge count>\"},{\"color\":\"gray\",\"italic\":false,\"text\":\" charge\"}]"\
]] $(charges)
```

### func_pmtl_tick
This function takes no arguments.

This function should be the main loop function to run the class's mechanics that relate to the player.
* If the class uses a consumable event score (e.g. `evc_xpbottles` for using experience bottles), they should activate from using that item and then unconditionally clear the event by setting the scoreboard value to 0.
  * Trinket code is ran beforehand, and if the event score was not consumed, the class can assume the player did not use their trinket instead.

### func_pmtl_use_ability
This function takes no arguments.

This function is ran when the player activates their Toss ability and they have a charge of the ability available.

### func_pmtl_end
This function takes no arguments.

This function is ran when the player has died and allows the class to perform additional beyond what the framework will handle. Missiles and timers created by the class are automatically cleaned up and handled by the framework and do not need to be handled here. The majority of classes can safely provide `cashgrab:util/noop` for this function.

### func_pmt_cts_icon
This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `slot` | String | The inventory slot to insert the item into |

This function should insert an item describing the class into the provided `slot`. This item must have the `minecraft:custom_data={is_cts_icon:1}` data component. Below can be used as a template to generate the icon item:
```
$item replace entity @a[tag=t_pm_owner,limit=1] $(slot) with minecraft:<item_id>[\
minecraft:item_name="[{\"color\":\"dark_aqua\",\"italic\":false,\"text\":\"<Class>\"},{\"color\":\"white\",\"text\":\" <class name>\"}]",\
minecraft:custom_data={is_cts_icon:1},\
minecraft:hide_additional_tooltip={},\
minecraft:lore=[\
"{\"color\":\"dark_gray\",\"italic\":true,\"text\":\"A brief description\"}",\
"{\"color\":\"dark_gray\",\"italic\":true,\"text\":\" of the class fantasy.\"}",\
]] 1
```

### func_pmtl_cts_tick
This function takes no arguments.

This function should be the simple loop function to negate any effects the player could create with the class's inventory while in CTS (they should generally be unable to affect players around them).
* If the class can generate a projectile of any kind (arrow, splash potion, snowball, etc.), the class should destroy those if the associated event score occurred.
* If the class uses a consumable event score (e.g. `evc_xpbottles` for using experience bottles), they should unconditionally clear the event by setting the scoreboard value to 0.

If none of the above bullet points apply, a class can often just provide `cashgrab:util/noop` for this function.

### func_pmt_score_kill
This function takes no arguments.

This function is ran near the end of a server tick if the player had scored a kill.

### trinket_default_hotbar_slot
Default hotbar slot used when player has configured their trinket position to be Class-Defined. Valid values are below:
| Value | Inventory Slot |
| --- | --- |
| -1 | weapon.offhand |
| 0 | hotbar.0 |
| 1 | hotbar.1 |
| 2 | hotbar.2 |
| 3 | hotbar.3 |