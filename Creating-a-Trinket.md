## Creating a Trinket
A _trinket_ can be any item that satisfies the following conditions:
1. Using the item decrements its own quantity.
2. Using the item increments an associated statistic that is tracked by a scoreboard objective. As a convention, this scoreboard value is a _consumable event score_ with a prefix of `evc_`.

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
s_trinket_name:"<trinket name>",\
func_pmt_init:"<your datapack>:trinkets/your_trinket/pmt_your_trinket_init",\
func_pmt_inv:"<your datapack>:trinkets/your_trinket/pmt_your_trinket_inv",\
func_pmtl_use_item:"<your datapack>:trinkets/your_trinket/pmtl_your_trinket_use_item",\
func_pmt_cts_icon:"<your datapack>:trinkets/your_trinket/pmt_your_trinket_cts_inv_icon",\
evc_usage_score:"<event score>",\
}
```

The members of the json object are as described below:
| Member | Type | Purpose |
| --- | --- | --- |
| `s_trinket_name` | String | Name of the trinket |
| `func_pmt_init` | Function Pointer | Function that initializes the trinket |
| `func_pmt_inv` | Function Pointer | Function that inserts the trinket into the player's inventory |
| `func_pmtl_use_item` | Function Pointer | Function to run when the trinket is used |
| `func_pmt_cts_icon` | Function Pointer | Function that inserts the CTS trinket icon into player inventory |
| `evc_usage_score` | Scoreboard Objective | Consumable event scoreboard objective associated with using the item |

More information on each function pointer is provided below.