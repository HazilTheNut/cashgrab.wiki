## Creating a Class
To add a new class to `cashgrab`, include a code snippet similar to below to the function in your datapack that a member of `#cashgrab:gt_load_post`:

```
data modify storage cashgrab:game_info classes append value {\
s_class_name:"Your Class",\
func_pmt_init:"<your datapack>:classes/your_class/pmt_<your class>_init",\
func_pmt_inv:"<your datapack>:classes/your_class/pmt_<your class>_inv",\
func_pmt_inv_ability_icon:"<your datapack>:classes/your_class/pmt_<your class>_inv_ability_icon",\
func_pmtl_tick:"<your datapack>:classes/your_class/pmtl_<your class>_tick",\
func_pmtl_use_ability:"<your datapack>:classes/your_class/pmtl_<your class>_use_ability",\
func_pmtl_end:"<your datapack>:classes/your_class/pmtl_<your class>_end",\
func_pmt_cts_icon:"<your datapack>:classes/your_class/pmt_<your class>_cts_inv_icon",\
func_pmtl_cts_tick:"<your datapack>:classes/your_class/pmtl_<your class>_cts_tick",\
}
```
The members of the json object are as described below:
| Member | Type | Purpose |
| --- | --- | --- |
| `s_class_name` | String | Name of the class |
| `func_pmt_init` | Function Pointer | Function that initializes the class |
| `func_pmt_inv` | Function Pointer | Function that populates player's inventory |
| `func_pmt_inv_ability_icon` | Function Pointer | Function that inserts the Toss ability icon into hotbar.4 |
| `func_pmtl_tick` | Function Pointer | Function to run every tick for the class during gameplay |
| `func_pmtl_use_ability` | Function Pointer | Function to run when activating the class's Toss ability |
| `func_pmtl_end` | Function Pointer | Function to run additional cleanup for the class not handled by the framework |
| `func_pmt_cts_icon` | Function Pointer | Function that inserts the CTS class icon into player inventory |
| `func_pmtl_cts_tick` | Function Pointer | Function to run every tick for the class during gameplay |

More information on each function pointer is provided below.

### func_pmt_init
This function takes no arguments.

This function should do the following:
* Set pm owner's `ability_cfg_cd_ms` scoreboard value to be the cooldown length of their Toss ability.
* Set pm owner's `ability_cfg_cd_charges_max` scoreboard value to be the maximum charge count of their Toss ability.
* Set pm owner's `ability_charges` to be their maximum Toss ability charge count.

### func_pmt_inv
This function takes no arguments.

This function should populate the player's inventory with the armor, weapons, and items they can use. In general, `cashgrab`'s approach to inventory management is that at any point, anything can run `cashgrab:util/pmt_inv_refresh` and the game can recreate the player's inventory based on the data it tracks of that player. The same approach should be used here if any parts of the inventory managed by the class can be dynamic (e.g. if you support placing an item in the player's offhand, running `func_pmt_inv` will insert the appropriate item in the player's offhand if it were there previously).

The player's boots should include the following data components (in general, the armor value should be 4+ and the speed bonus should be 0.2 or greater):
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
| Argument | Type | Purpose |
| --- | --- | --- |
| `charges` | Integer | Number of charges to display |

This function should insert the icon for the class's Toss ability into hotbar.4 with a quantity equal to `charges`. Below can be used as a template to generate the icon item:
```
$item replace entity @a[tag=t_pm_owner,limit=1] hotbar.4 with minecraft:<item_id>[\
minecraft:item_name="[{\"color\":\"green\",\"italic\":false,\"text\":\"[Toss]\"},{\"color\":\"white\",\"text\":\" <ability name>\"}]",\
minecraft:hide_additional_tooltip={},\
minecraft:lore=[\
"{\"color\":\"dark_gray\",\"italic\":true,\"text\":\"Toss any item to use.\"}",\
"{\"color\":\"gray\",\"italic\":false,\"text\":\"Insert description here\"}",\
"{\"color\":\"dark_gray\",\"italic\":false,\"text\":\"=====\"}",\
"[{\"color\":\"yellow\",\"italic\":false,\"text\":\"<cooldown, in secs>\"},{\"color\":\"gray\",\"italic\":false,\"text\":\" sec cooldown for \"},{\"color\":\"yellow\",\"italic\":false,\"text\":\"<max charge count>\"},{\"color\":\"gray\",\"italic\":false,\"text\":\" charge\"}]"\
]] $(charges)
```