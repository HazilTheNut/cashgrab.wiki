## Overview
`cashgrab` organizes its functions into the directories below:
* `base` contains functions used in the core framework not intended to be called by classes, trinkets, or plugins.
* `classes` contains function runners and a directory for each class implemented in `cashgrab`
* `trinkets` contains function runners and a directory for the Vigor Flask trinket implemented in `cashgrab`
* `util` contains functions that act as abstraction layer between the core framework and classes, trinkets, and plugins.

To maintain this abstraction layer, only the functions listed in the `util` directory will be described below:
* [cashgrab:util/find_eid_grabbed_by](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilfind_eid_grabbed_by)
* [cashgrab:util/find_eid_owned_by](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilfind_eid_owned_by)
* [cashgrab:util/find_eid_self](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilfind_eid_self)
* [cashgrab:util/noop](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnoop)
* [cashgrab:util/npe_calc_facing_vector](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_calc_facing_vector)
* [cashgrab:util/npe_col_detect_entity](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_col_detect_entity)
* [cashgrab:util/npe_col_detect_terrain](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_col_detect_terrain)
* [cashgrab:util/npe_col_entity_filter_allies](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_col_entity_filter_allies)
* [cashgrab:util/npe_col_entity_filter_hostile](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_col_entity_filter_hostile)
* [cashgrab:util/npe_col_entity_filter_none](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_col_entity_filter_none)
* [cashgrab:util/npe_col_entity_filter_owner](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_col_entity_filter_owner)
* [cashgrab:util/npe_create_missile](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_create_missile)
* [cashgrab:util/npe_create_timer](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_create_timer)
* [cashgrab:util/npe_dmg](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_dmg)
* [cashgrab:util/npe_eid_acquire](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_eid_acquire)
* [cashgrab:util/npe_eid_find_owner](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_eid_find_owner)
* [cashgrab:util/npe_eid_find_peers](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_eid_find_peers)
* [cashgrab:util/npe_eid_find_self](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_eid_find_self)
* [cashgrab:util/npe_eid_find_subs](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_eid_find_subs)
* [cashgrab:util/npe_raycast](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_raycast)
* [cashgrab:util/npe_record_position](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_record_position)
* [cashgrab:util/pmt_inv_ability_icon_argloader](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilpmt_inv_ability_icon_argloader)
* [cashgrab:util/pmt_inv_coins_argloader](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilpmt_inv_coins_argloader)
* [cashgrab:util/pmt_inv_refresh](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilpmt_inv_refresh)
* [cashgrab:util/pmt_inv_trinket_argloader](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilpmt_inv_trinket_argloader)

You will commonly call these functions:
* [cashgrab:util/find_eid_self](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilfind_eid_self)
* [cashgrab:util/noop](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnoop)
* [cashgrab:util/npe_col_detect_entity](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_col_detect_entity)
* [cashgrab:util/npe_create_missile](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_create_missile)
* [cashgrab:util/npe_create_timer](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_create_timer)
* [cashgrab:util/npe_dmg](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_dmg)
* [cashgrab:util/npe_raycast](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_raycast)

## cashgrab:util/find_eid_grabbed_by
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

This function assumes no execution context.

This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `eid` | Integer | EID Value to search for |

Clears all players and entities of the `t_eid_matches` tag, then tags all players and entities with `t_eid_matches` whose `eid_grabbed_by` scoreboard value is equal to the `eid` argument.

The `t_eid_matches` tag is easily overwritten and you should assume that they cease to be valid once you call another function.

## cashgrab:util/find_eid_owned_by
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

This function assumes no execution context.

This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `eid` | Integer | EID Value to search for |

Clears all players and entities of the `t_eid_matches` tag, then tags all players and entities with `t_eid_matches` whose `eid_owner` scoreboard value is equal to the `eid` argument.

The `t_eid_matches` tag is easily overwritten and you should assume that they cease to be valid once you call another function.

## cashgrab:util/find_eid_self
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

This function assumes no execution context.

This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `eid` | Integer | EID Value to search for |

Clears all players and entities of the `t_eid_matches` tag, then tags all players and entities with `t_eid_matches` whose `eid_self` scoreboard value is equal to the `eid` argument.

The `t_eid_matches` tag is easily overwritten and you should assume that they cease to be valid once you call another function.

## cashgrab:util/noop
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

This function does nothing, and is intended as a "no-op" instruction you can provide as a function pointer in various data structures when you want nothing to occur when that pointer is called.

### cashgrab:util/npe_calc_facing_vector
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity
* at: the entity
* facing as: the direction to calculate the facing vector

This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `magnitude` | Double | Magnitude of the output vector data |

Calculates the vector of the execution facing direction and stores the data onto the following command executor's scoreboard values:
* `facing_vector_x_mm`: x axis component of vector, scaled by `magnitude`, in millimeters.
* `facing_vector_y_mm`: y axis component of vector, scaled by `magnitude`, in millimeters.
* `facing_vector_z_mm`: z axis component of vector, scaled by `magnitude`, in millimeters.
* `facing_vector_yaw_mdeg`: Yaw value of vector, in millidegrees.
* `facing_vector_pitch_mdeg`: Pitch value of vector, in millidegrees.

## cashgrab:util/npe_col_detect_entity
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity
* at: the location being checked for collision

This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `func_npe_entity_filter` | Function Pointer | Entity collision filter function |

Returns 1 if there is a collision with a valid entity as determined by `func_npe_entity_filter`, and 0 otherwise. 

`func_npe_entity_filter` should clear the `t_collision_candidate` tag from all entities and tag players and entities with an `eid_state` scoreboard value of 2 with `t_collision_candidate` that are valid for that entity collision filter function. You should **not** use `cashgrab:util/noop` for `func_npe_entity_filter`, and below are entity collision filter functions provided by `cashgrab` for most common uses of collision detection:

| Collision Detection Function | Purpose |
| --- | --- |
| `cashgrab:util/npe_col_entity_filter_allies` | Colliding with allies; currently, team gameplay is not implemented and this has the same effect as `cashgrab:util/npe_col_entity_filter_owner` |
| `cashgrab:util/npe_col_entity_filter_hostile` | Colliding with entities hostile to the owner |
| `cashgrab:util/npe_col_entity_filter_none` | Colliding with no entity; this should be used instead of `cashgrab:util/noop` |
| `cashgrab:util/npe_col_entity_filter_owner` | Colliding with the entity's owner |

## cashgrab:util/npe_col_detect_terrain
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity
* at: the location being checked for collision

This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `delta_x` | Double | Change in x position towards next location |
| `delta_y` | Double | Change in y position towards next location |
| `delta_z` | Double | Change in z position towards next location |
| `col_terrain_allowed` | Block or Block Tag | Block tag or block type that describes what counts as not solid collision |

Returns 1 if there is a collision with terrain at the next location described by `delta_x`, `delta_x`, and `delta_x` offset from the execution location, and 0 otherwise. Below are some common blocks and block tags used for `col_terrain_allowed`:
* `minecraft:air` is useful if you are trying to build block structures without modifying map terrain.
* `#cashgrab:nonsolid` includes block types players can freely move through.
* `#cashgrab:partialsolid` includes `#cashgrab:nonsolid` and block types whose collision does not occupy its entire block, such as fences or doors.
  * Despite mostly fitting the definition, `#cashgrab:partialsolid` does not include slabs or stairs.

## cashgrab:util/npe_col_entity_filter_allies
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity

This function takes no arguments.

Removes the `t_collision_candidate` tag from all entities and tags all entities allied with the entity's owner as `t_collision_candidate`. Currently, this only tags the entity's owner with `t_collision_candidate`.

The `t_collision_candidate` tag is easily overwritten and you should assume that they cease to be valid once you call another function.

## cashgrab:util/npe_col_entity_filter_hostile
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity

This function takes no arguments.

Removes the `t_collision_candidate` tag from all entities and tags all entities hostile to the entity's owner as `t_collision_candidate`.

The `t_collision_candidate` tag is easily overwritten and you should assume that they cease to be valid once you call another function.

## cashgrab:util/npe_col_entity_filter_none
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity

This function takes no arguments.

Removes the `t_collision_candidate` tag from all entities.

The `t_collision_candidate` tag is easily overwritten and you should assume that they cease to be valid once you call another function.

## cashgrab:util/npe_col_entity_filter_owner
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity

This function takes no arguments.

Removes the `t_collision_candidate` tag from all entities and tags the entity's owner with `t_collision_candidate`.

The `t_collision_candidate` tag is easily overwritten and you should assume that they cease to be valid once you call another function.

## cashgrab:util/npe_create_missile
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity
* at: the entity
* facing as: the entity

This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `f_speed_mpt` | Float | Missile travel speed, in meters per tick. This value should be between 0 and 1 |
| `i_lifetime_ticks` | Integer | Number of ticks the missile persists for |
| `i_origin_loc` | Integer | Where the missile originates. See below |
| `f_focal_dist_m` | Float | When `i_origin_loc` is nonzero, determines the focal distance of missile trajectory |
| `i_gravity_my_mmpt` | Integer | Initial vertical velocity, in millimeters per tick |
| `i_gravity_const_mmpt2` | Integer | Gravitational acceleration of missile, in millimeters per tick^2 |
| `f_tracking_scalar` | Float | Scale factor of missile tracking. This value should be between 0 and 1 |
| `t_missile_name` | String | Tag that will be applied to missile |
| `col_terrain_allowed` | Block or Block Tag | Blocks considered to be not solid collision for missile |
| `func_npe_entity_filter` | Function Pointer | Entity collision filter function |
| `func_npe_tracking_filter` | Function Pointer | Entity collision filter function to apply tracking against |
| `func_npe_start` | Function Pointer | Function to run when missile starts |
| `func_npe_tick` | Function Pointer | Function to run every server tick |
| `func_npe_end` | Function Pointer | Function to run when missile ends |
| `b_assign_as_peer` | Boolean | Set to nonzero to assign missile `eid_owner` to executor's `eid_owner`. PMs should typically set `b_assign_as_peer` to 1 to make the player the owner of the missile. |

Below can be used as a template for calling this function (this generates a missile that collides with enemies):
```
function cashgrab:util/npe_create_missile {\
f_speed_mpt:0.7f,\
i_lifetime_ticks:50,\
i_origin_loc:1,\
f_focal_dist_m:35,\
i_gravity_vy_mmpt:0,\
i_gravity_const_mmpt2:0,\
t_missile_name:"<tag your missile with something unique>",\
f_tracking_scalar:0.0f,\
col_terrain_allowed:"#cashgrab:partialsolid",\
func_npe_entity_filter:"cashgrab:util/npe_col_entity_filter_hostile",\
func_npe_tracking_filter:"cashgrab:util/noop",\
func_npe_start:"<your start function here>",\
func_npe_tick:"<your tick function here>",\
func_npe_end:"<your end function here>",\
b_assign_as_peer:1,\
}
```

A missile will continue to fly forwards each server tick until either it collides with block terrain or an valid entity as determined by the provided `func_npe_entity_filter`. The functions used for `func_npe_entity_filter` are the same as described in [cashgrab:util/npe_col_detect_entity](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_col_detect_entity).

The value of `i_origin_loc` determines where the missile originates from the execution location:
| `i_origin_loc` | Reason |
| --- | --- |
| 0 | The missile originates from the execution location and facing angle. When running `cashgrab:util/npe_create_missile` as a PM, you may need to `execute positioned ~ ~1.625 ~` to be at the player's eye height (anchoring at eyes does not work). |
| 1 | The missile originates from the right hand and is angled towards a point `f_focal_dist_m` along the facing vector. |
| 2 | The missile originates from the left hand and is angled towards a point `f_focal_dist_m` along the facing vector. |

PMs that run `cashgrab:util/create_missile` with an `i_origin_loc` of 1 or 2 do not need to vertically offset the function execution. Originating a missile from the right or left hand has a better visual appeal to the player but introduces inaccuracies in the aiming of the missile that is compensated for by angling the missile towards a focal point `f_focal_dist_m` along the facing vector.

`b_assign_as_peer` determines how ownership is declared for the missile. A `b_assign_as_peer` of 0 assigns the executor as the owner of the missile while a `b_assign_as_peer` of 1 assigns the owner of the executor as the owner of the missile. PMs should generally provide a `b_assign_as_peer` of 1.

### func_npe_start
`func_npe_start` is run as the missile, at and facing as the missile, after it has been initialized.

### func_npe_tick
`func_npe_tick` is run as the missile, at and facing as the missile, on every server tick, including when the missile is in stasis. This allows missiles to display particles while in stasis, though the function implementation must account for this if the missile does anything more consequential than display particles. Below can be used to detect if the missile is in stasis and exit the function early:
```
execute if score @s stasis_state matches 1..2 run return 0
```

You are able to modify the flight angle of the missile by writing to the missile's `mis_func_tick_dyaw_mdeg` and `mis_func_tick_dpitch_mdeg` scoreboard values, which modifies the missile's yaw and pitch respectively that server tick, in millidegrees. To continually reorient the missile, you must modify those scoreboard values each server tick.

Modifying a missile's `mis_func_tick_dyaw_mdeg` and `mis_func_tick_dpitch_mdeg` scoreboard values causes the missile to recalculate its velocity, though for more advanced usage of missile mechanics you can directly apply the following tags to force these calculations to occur:
* `t_missile_calc_base_vel` causes the missile to recalculate its base velocity (determined by its facing angle and speed without the effect of gravity) and tag itself with `t_missile_write_vel_to_data`
* `t_missile_write_vel_to_data` causes the missile to write its scoreboard velocity data to its NBT data, which enacts the alteration in its velocity.

### func_npe_end
`func_npe_tick` is run as the missile, at and facing as the missile, when the missile ends. This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `end_reason` | Integer | Enumerated reason of why the missile ended |

`end_reason`'s enumeration is the following:
| `end_reason` | Reason |
| --- | --- |
| 0 | The missile was cleaned up. The missile should not cause other things to occur. |
| 1 | The missile was cleaned up due the owner player dying. |
| 10 | The missile reached the end of its lifetime. |
| 20 | The missile hit some terrain. |
| 30 | The missile hit one or more entities. Entities collided with are uniquely tagged with `t_collision_found`. |

### Missile Gravity
Values of `i_gravity_const_mmpt2` greater than 0 enables gravity for the missile, causing the missile to fall as it flies. When gravity is enabled, `i_gravity_vy_mmpt` alters the trajectory with an initial vertical velocity. 

When a missile with gravity hits solid terrain, the missile reorients itself pointed downwards and resets its vertical velocity. After hitting solid terrain a second time, a missile with gravity finally calls `func_npe_end` with an `end_reason` of 1.

Some sample gravity parameters are described below:
| | Short Throw | Long Throw | Upwards Toss |
| --- | --- | --- | --- |
| `i_gravity_vy_mmpt` | 250 | 75 | 500 |
| `i_gravity_const_mmpt2` | 100 | 20 | 40 |

Enabling gravity for a missile imposes a minor performance impact.

### Missile Tracking
Values of `f_tracking_scalar` greater than 0 enables tracking for the missile. The missile will track towards nearby entities that are considered valid to the `func_npe_tracking_filter` function. `func_npe_tracking_filter` is an entity collision filter function (though used for finding tracking targets in this context) and uses the same types of functions as [cashgrab:util/npe_col_detect_entity](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_col_detect_entity).

`f_tracking_scalar` should be within 0 and 1. Values close to 0 are easy to dodge while an `f_tracking_scalar` of 1 is nearly impossible to avoid without special abilities.

During flight, you can enable a missile's tracking by writing a floating point number to the Marker entity's `data.f_tracking_scalar`, a function pointer to `data.func_npe_tracking_filter`, and then tag the missile with `t_missile_has_tracking` and `t_missile_init_tracking`.

Enabling tracking for a missile imposes a significant performance impact.

## cashgrab:util/npe_create_timer
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity
* at: the entity

This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `i_lifetime_ticks` | Integer | Number of ticks the timer persists for |
| `b_anchor_at_pos` | Integer | Affects location of timer operation. See below |
| `t_timer_name` | String | Tag that will be applied to timer |
| `func_npe_start` | Function Pointer | Function to run when timer starts |
| `func_npe_tick` | Function Pointer | Function to run every server tick |
| `func_npe_end` | Function Pointer | Function to run when timer ends |
| `b_assign_as_peer` | Boolean | Set to nonzero to assign timer `eid_owner` to executor's `eid_owner`. PMs should typically set `b_assign_as_peer` to 1 to make the player the owner of the timer. |

Below can be used as a template for calling this function (this creates a timer that is anchored at the location the function was called):
```
function cashgrab:util/npe_create_timer {\
i_lifetime_ticks:300,\
b_anchor_at_pos:1,\
t_timer_name:"<tag your timer with something unique>",\
func_npe_start:"<your start function here>",\
func_npe_tick:"<your tick function here>",\
func_npe_end:"<your end function here>",\
b_assign_as_peer:1,\
}
```

A timer will count down at each server tick for the provided `i_lifetime_ticks` duration. Timers are useful for continually running a function for a period of server ticks, to wait until time passes before running a function, or both.

The value for `b_anchor_at_pos` affects the location where `func_npe_start`, `func_npe_tick`, and `func_npe_end` are ran:
| `b_anchor_at_pos` | Location |
| --- | --- |
| 0 | At the timer's owner's location. Timers with a `b_anchor_at_pos` of 0 are immune to stasis. The owner of the timer is tagged with `t_timer_owner` when the functions are ran. |
| 1 | At the location where `cashgrab:util/npe_create_timer` is ran. |

`b_assign_as_peer` determines how ownership is declared for the timer. A `b_assign_as_peer` of 0 assigns the executor as the owner of the timer while a `b_assign_as_peer` of 1 assigns the owner of the executor as the owner of the timer. PMs should generally provide a `b_assign_as_peer` of 1.

### func_npe_start
`func_npe_start` is run as the timer, at and facing as based on the provided `b_anchor_at_pos`, after it has been initialized.

### func_npe_tick
`func_npe_tick` is run as the timer, at and facing as based on the provided `b_anchor_at_pos`, on each server tick it is alive.

### func_npe_end
`func_npe_end` is run as the timer, at and facing as based on the provided `b_anchor_at_pos`, when the timer ends. This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `end_reason` | Integer | Enumerated reason of why the timer ended |

`end_reason`'s enumeration is the following:
| `end_reason` | Reason |
| --- | --- |
| 0 | The timer was cleaned up. The timer should not cause other things to occur. |
| 1 | The timer was cleaned up due to the owner player dying. |
| 10 | The timer reached the end of its lifetime. |

## cashgrab:util/npe_dmg
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity

This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `d_dmg_amount` | Double | Amount of damage to deal |
| `s_dmg_type` | String | Resource locator to type of damage dealt |
| `t_dmg_target` | String | Entities tagged with this will take damage |
| `t_dmg_by` | String | Entity tagged with this is who/what dealt the damage. This should typically be a player or an entity they own, such as a missile or timer. |
| `t_dmg_from` | String | Entity tagged with this is responsible for dealing the damage. This should typically be a player. |
| `b_remove_tags` | Boolean | Set to remove the `t_dmg_target`, `t_dmg_by`, and `t_dmg_from` tags from all entities afterwards |

Below can be used as a template for calling this function:
```
function cashgrab:util/npe_dmg {\
d_dmg_amount:5.0,\
s_dmg_type:"minecraft:player_attack",\
t_dmg_target:"<tag you are using to identify who or what is taking damage>",\
t_dmg_by:"<tag you are using to identify who or what is dealing the damage>",\
t_dmg_from:"<tag you are using to identify who is responsible for dealing the damage>",\
b_remove_tags:1\
}
```

This function deals `d_dmg_amount` damage to the entities tagged with provided `t_dmg_target` tag. Tagging the player that originated the damage effect with the provided `t_dmg_from` is important for properly granting credit to the player if the damage scores a kill. This function effectively wraps around the `/damage` command but accounts for ensuring PMs are the executors of the command.

Typically, calling this function involves applying a series tags that will be used for `t_dmg_target`, `t_dmg_by`, and `t_dmg_from` before calling `cashgrab:util/npe_dmg`. Setting `b_remove_tags` to 1 allows the framework to remove those tags for you after dealing the damage, simplifying your usage of the function.

## cashgrab:util/npe_eid_acquire
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity

This function takes no arguments.

Issues an EID to the command executor and promotes its `eid_state` to 1 if it were 0. Calling `cashgrab:util/npe_create_missile` or `cashgrab:util/npe_create_timer` will do this for you, but this function can be called directly when creating other types of entities.

## cashgrab:util/npe_eid_find_owner
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity

This function takes no arguments.

Sets the `eid_compare` of all entities with a valid EID to 0 iff the executor's `eid_owner` = the entity's `eid_self`, and an integer greater than 1 otherwise. 

This function is mostly legacy code and cannot be used to locate players. However, this function does not perform any argument substitution, which means it may run slightly faster than `cashgrab:util/find_eid_self`, `cashgrab:util/find_eid_owned_by`, or `cashgrab:util/find_eid_grabebd_by` in situations where the entity you are searching for is not expected to be a player.

## cashgrab:util/npe_eid_find_peers
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity

This function takes no arguments.

Sets the `eid_compare` of all entities with a valid EID to 0 iff the executor's `eid_owner` = the entity's `eid_owner`, and an integer greater than 1 otherwise. 

This function is mostly legacy code and cannot be used to locate players. However, this function does not perform any argument substitution, which means it may run slightly faster than `cashgrab:util/find_eid_self`, `cashgrab:util/find_eid_owned_by`, or `cashgrab:util/find_eid_grabebd_by` in situations where the entity you are searching for is not expected to be a player.

## cashgrab:util/npe_eid_find_self
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity

This function takes no arguments.

Sets the `eid_compare` of all entities with a valid EID to 0 iff the executor's `eid_self` = the entity's `eid_self`, and an integer greater than 1 otherwise. 

This function is mostly legacy code and cannot be used to locate players. However, this function does not perform any argument substitution, which means it may run slightly faster than `cashgrab:util/find_eid_self`, `cashgrab:util/find_eid_owned_by`, or `cashgrab:util/find_eid_grabebd_by` in situations where the entity you are searching for is not expected to be a player.

## cashgrab:util/npe_eid_find_subs
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-player entity

This function takes no arguments.

Sets the `eid_compare` of all entities with a valid EID to 0 iff the executor's `eid_self` = the entity's `eid_owner`, and an integer greater than 1 otherwise. 

This function is mostly legacy code and cannot be used to locate players. However, this function does not perform any argument substitution, which means it may run slightly faster than `cashgrab:util/find_eid_self`, `cashgrab:util/find_eid_owned_by`, or `cashgrab:util/find_eid_grabebd_by` in situations where the entity you are searching for is not expected to be a player.

## cashgrab:util/npe_raycast
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a non-plyer entity

This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `i_range_m` | Integer | Maximum raycast distance, in meters. Longer distances impose greater performance costs. |for |
| `i_origin_loc` | Integer | Where the raycast originates. See below |
| `col_terrain_allowed` | Block or Block Tag | Blocks considered to be not solid collision for missile |
| `b_fit_player` | Boolean | If nonzero, raycast will call `func_npe_end` at a location where a player entity could fit if the raycast collides with terrain |
| `func_npe_entity_filter` | Function Pointer | Entity collision filter function |
| `func_npe_step` | Function Pointer | Function to run at each step of the raycast |
| `func_npe_end` | Function Pointer | Function to run where the raycast ends |

Below can be used as a template for calling this function:
```
function cashgrab:util/npe_raycast {\
i_range_m:8,\
i_origin_loc:1,\
col_terrain_allowed:"#cashgrab:partialsolid",\
b_fit_player:0,\
func_npe_entity_filter:"cashgrab:util/npe_col_entity_filter_hostile",\
func_npe_step:"<your step function here>",\
func_npe_end:"<your end function here>",\
}
```

This function performs a raycast within a single server tick that allows scanning for collision along a line. Calling `cashgrab:util/npe_raycast` every server tick and/or over long distances are discouraged as that can cause significant server performance issues. Each step of the raycast proceeds 0.5 meters forwards along its path.

The value of `i_origin_loc` determines where the raycast originates from the execution location:
| `i_origin_loc` | Reason |
| --- | --- |
| 0 | The raycast originates from the execution location and facing angle. When running `cashgrab:util/npe_raycast` as a PM, you may need to `execute positioned ~ ~1.625 ~` to be at the player's eye height (anchoring at eyes does not work). |
| 1 | The raycast originates from the right hand and is angled towards a point `i_range_m` along the facing vector. |
| 2 | The raycast originates from the left hand and is angled towards a point `i_range_m` along the facing vector. |

Setting `b_fit_player` to 1 causes the raycast, if it collides with terrain, to adjust the location where `func_npe_end` is called to ensure the location is where a player or entity 2 meters tall can be safely placed. `b_fit_player` is useful for teleportation and spawning entities.

### func_npe_end
`func_npe_end` is run as the command executor when the raycast reaches its end. This function takes the following arguments:
| Argument | Type | Description |
| --- | --- | --- |
| `end_reason` | Integer | Enumerated reason of why the raycast ended |

`end_reason`'s enumeration is the following:
| `end_reason` | Reason |
| --- | --- |
| 10 | The raycast reached the end of its range. |
| 20 | The raycast collided with terrain. |
| 30 | The raycast hit one or more entities. Entities collided with are uniquely tagged with `t_collision_found`. |

## cashgrab:util/npe_record_position
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a nonplayer entity

This function takes no arguments.

Copies the entity executor's Pos NBT data to its `pos_x_mm`, `pos_y_mm`, and `pos_z_mm` scoreboard values, in millimeters.

## cashgrab:util/pmt_inv_ability_icon_argloader
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a player monitor (PM)
* Player owner is tagged with t_pm_owner

This function takes no arguments.

Refreshes the player owner's inventory display for their Toss ability.

## cashgrab:util/pmt_inv_coins_argloader
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a player monitor (PM)
* Player owner is tagged with t_pm_owner

This function takes no arguments.

Refreshes the player owner's inventory display for their coin counter.

## cashgrab:util/pmt_inv_refresh
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a player monitor (PM)
* Player owner is tagged with t_pm_owner

This function takes no arguments.

Refreshes all elements of the player owner's inventory display.

## cashgrab:util/pmt_inv_trinket_argloader
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#overview)

Context:
* as: a player monitor (PM)
* Player owner is tagged with t_pm_owner

This function takes no arguments.

Refreshes the player owner's inventory display for their trinket item.