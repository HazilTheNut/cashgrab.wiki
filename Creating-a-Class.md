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