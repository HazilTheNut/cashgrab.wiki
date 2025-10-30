## Creating a Trinket
A _trinket_ can be any item that satisfies the following conditions:
1. Using the item decrements its own quantity.
2. Using the item increments an associated statistic that is tracked by a scoreboard objective. As a convention, this scoreboard value is a _consumable event score_ with a prefix of `evc_`.

The `minecraft:consumable` item data component can be used to convert items that don't fit the above criteria into a form that works as a trinket.

`cashgrab` provides a handful of existing consumable event scores usable by classes and trinkets, though you may also define your own in your member function of `#cashgrab:gt_load_post`:
| Scoreboard Objective | Statistic |
| --- | --- |
| `evc_maps` | `minecraft.used:minecraft.map` |
| `evc_xpbottles` | `minecraft.used:minecraft.experience_bottle` |
| `evc_snowballs` | `minecraft.used:minecraft.snowball` |
| `evc_eggs` | `minecraft.used:minecraft.egg` |
| `evc_gold_axe_break` | `minecraft.broken:minecraft.golden_axe` |
| `evc_potions` | `minecraft.used:minecraft.potion` |
| `evc_splash_potions` | `minecraft.used:minecraft.splash_potion` |

To add a new trinket to `cashgrab`, include a code snippet similar to below to the function in your datapack that a member of `#cashgrab:gt_load_post`:
```
data modify storage cashgrab:game_info trinkets append value {\
format:1,\
s_trinket_name:"<trinket name>",\
func_pmt_init:"<your datapack>:trinkets/your_trinket/pmt_your_trinket_init",\
func_pmt_inv:"<your datapack>:trinkets/your_trinket/pmt_your_trinket_inv",\
func_pmtl_use_item:"<your datapack>:trinkets/your_trinket/pmtl_your_trinket_use_item",\
func_pmt_cts_icon:"<your datapack>:trinkets/your_trinket/pmt_your_trinket_cts_inv_icon",\
evc_usage_score:"<event score>",\
}
```

The members of the json object are as described below:
| Member | Type | Description |
| --- | --- | --- |
| `format` | Integer | Format number of the data structure |
| `s_trinket_name` | String | Name of the trinket |
| `func_pmt_init` | Function Pointer | Function that initializes the trinket |
| `func_pmt_inv` | Function Pointer | Function that inserts the trinket into the player's inventory |
| `func_pmtl_use_item` | Function Pointer | Function to run when the trinket is used |
| `func_pmt_cts_icon` | Function Pointer | Function that inserts the CTS trinket icon into player inventory |
| `evc_usage_score` | Scoreboard Objective | Consumable event scoreboard objective associated with using the item |

More information on each function pointer is provided below.

### func_pmt_init
This function takes no arguments.

This function should do the following:
* Set pm owner's `trinket_charges_max` scoreboard value to be the maximum count of the trinket.
* Set pm owner's `trinket_charges` scoreboard value to be the maximum count of the trinket.
* If the trinket uses a consumable event score (e.g. `evc_xpbottles` for using experience bottles), they should clear the event by setting the scoreboard value to 0.

### func_pmt_inv
This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `charges` | Integer | Trinket quantity |
| `charges_max` | Integer | Maximum trinket quantity |
| `slot` | String | Inventory slot to insert the trinket into |

This function should insert the trinket with the provided `charge` count into the provided `slot`. This item must have the `minecraft:custom_data={is_trinket:1}` data component. Below can be used as a template to generate the trinket item:
```
$item replace entity @a[tag=t_pm_owner,limit=1] $(slot) with minecraft:<item_id>[\
minecraft:item_name="[{\"color\":\"green\",\"italic\":false,\"text\":\"[Use $(charges)/$(charges_max)]\"},{\"color\":\"white\",\"text\":\" <trinket name>\"}]",\
minecraft:custom_data={is_trinket:1},\
minecraft:lore=[\
"{\"color\":\"gray\",\"italic\":false,\"text\":\"If the trinket needs a description\"}",\
"{\"color\":\"gray\",\"italic\":false,\"text\":\" to explain how it works,\"}",\
"{\"color\":\"gray\",\"italic\":false,\"text\":\" provide that here.\"}"],\
] $(charges)
```

### func_pmtl_use_item
This function takes no arguments.

This function is ran when the player uses the trinket.

### func_pmt_cts_icon
This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `slot` | String | The inventory slot to insert the item into |

This function should insert an item describing the trinket into the provided `slot`. This item must have the `minecraft:custom_data={is_cts_icon:1}` data component. Below can be used as a template to generate the icon item:
```
$item replace entity @a[tag=t_pm_owner,limit=1] $(slot) with minecraft:<item_id>[\
minecraft:item_name="[{\"color\":\"dark_green\",\"italic\":false,\"text\":\"<Trinket>\"},{\"color\":\"white\",\"text\":\" <trinket name>\"}]",\
minecraft:custom_data={is_cts_icon:1},\
minecraft:lore=[\
"{\"color\":\"gray\",\"italic\":false,\"text\":\"You can reuse the lore of the actual\"}",\
"{\"color\":\"gray\",\"italic\":false,\"text\":\" item if it has lore. If not, you can\"}",\
"{\"color\":\"gray\",\"italic\":false,\"text\":\" leave out the minecraft:lore data component.\"}"],\
] 1
```