## Overview
`cashgrab:load` lists all commonly-usable scoreboard values. Any scoreboard with a double underscore (`__`) prefix are intended to be privately available only to the core framework. Reading or writing from those values may cause unsupported behaviors, and thus they will not be covered here.

Scoreboard objectives, scoreboard constants, and related tags are grouped together as follows:
* [Class Variables](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#class-variables)
* [Consumable Events](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#consumable-events)
* [Developer Tools](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#developer-tools)
* [EID System](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#eid-system)
* [end_reason Enumeration](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#end_reason-enumeration)
* [Entity Position and Rotation](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#entity-position-and-rotation)
* [Game Objectives](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#game-objectives)
* [Grabbing](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#grabbing)
* [Kill Scoring](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#kill-scoring)
* [Listenable Events](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#listenable-events)
* [Missiles](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#missiles)
* [Numbers](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#numbers)
* [Player Activity State](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#player-activity-state)
* [Player Input States](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#player-input-states)
* [Player Statistics](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#player-statistics)
* [Raycasting](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#raycasting)
* [Stasis](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#stasis)
* [Temporary Values](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#temporary-values)
* [Timers](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#timers)
* [Toss Ability](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#toss-ability)
* [Trinket System](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#trinket-system)

A notation of "R/W" is used to indicate if a value should be read from, written to, or both.

### Binary-Transitioning States
Various scoreboard objectives are Binary-Transitioning States. Their values are described below:
| Value | Description |
| --- | --- |
| -1 | False, but this value was true the previous server tick. |
| 0 | False |
| 1 | True |
| 2 | True, but this value was false the previous server tick. |

-1 and 0 values are "false-y" while 1 and 2 values are "truth-y".

## Class Variables
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

Class Variables (with prefix `cv_`) are general-use scoreboard values that are set to 0 when the class initializes (this occurs prior to running `func_pmt_init`).

### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `cv_A` | Any entity | R/W | General-use for class functions. |
| `cv_B` | Any entity | R/W | General-use for class functions. |
| `cv_C` | Any entity | R/W | General-use for class functions. |
| `cv_D` | Any entity | R/W | General-use for class functions. |
| `cv_E` | Any entity | R/W | General-use for class functions. |
| `cv_F` | Any entity | R/W | General-use for class functions. |
| `cv_G` | Any entity | R/W | General-use for class functions. |
| `cv_H` | Any entity | R/W | General-use for class functions. |

## Consumable Event Scores
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

Consumable event scores (with prefix `evc_`) are scoreboard objectives that are not manually set to 0 at the end of a server tick. These events can be consumed by a function by setting them to 0. Often, consumable event scores are used to mediate item usage between trinket and class code. For example, the `evc_xpbottles` event is consumed by both the Accelerator trinket and the Griefer's Creeper in a Bottle ability. Trinket code is evaluated before class code, so using the Accelerator consumes the event and prevents Creeper in a Bottle from also activating.

### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `evc_eggs` | Players | R/W | Consumable event for `minecraft.used:minecraft.egg` statistic. |
| `evc_gold_axe_break` | Players | R/W | Consumable event for `minecraft.broken:minecraft.golden_axe` statistic. |
| `evc_maps` | Players | R/W | Consumable event for `minecraft.used:minecraft.map` statistic. |
| `evc_snowballs` | Players | R/W | Consumable event for `minecraft.used:minecraft.snowball` statistic. |
| `evc_potions` | Players | R/W | Consumable event for `minecraft.used:minecraft.potion` statistic. |
| `evc_splash_potions` | Players | R/W | Consumable event for `minecraft.used:minecraft.splash_potion` statistic. |
| `evc_xpbottles` | Players | R/W | Consumable event for `minecraft.used:minecraft.experience_bottle` statistic. |

The `cashgrab_ex` datapack demonstrates creating new consumable event scoreboard objectives for your specific implementation.

## Developer Tools
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

Below are for developer use only.

### Scoreboard Constants
| Name | Scoreboard Objective | Access | Value | Description |
| --- | --- | --- | --- | --- | 
| `DEVELOPER_MODE` | `num` | N/A | 0 (by default) | Setting this to 1 disables logic that handles player `activity_state` progression, enables Mapmaker class to be selected, and scoreboard sidebar display management. This value is written to in `cashgrab:runtime_config`. |

## EID System
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

Below are scoreboard objectives and tags related to the EID system and cleanup procedures.

### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `eid_compare` | Non-player entities | R | Comparison value written to by legacy EID search functions (`cashgrab:util/npe_eid_find_owner`, `cashgrab:util/npe_eid_find_peers`, `cashgrab:util/npe_eid_find_self`, and `cashgrab:util/npe_eid_find_subs`). A value of 0 represents a match of the search while positive nonzero values represent a nonmatch. |
| `eid_owner` | Any entity | R/W | The EID of the entity that owns this entity. Entities with no owner have an `eid_owner` value of 0. When an entity is cleaned up, all entities they own are also cleaned up. |
| `eid_self` | Any entity | R | EID of the entity. This value can be initialized by calling `cashgrab:util/npe_eid_acquire` as the entity. |
| `eid_state` | Any entity | R/W | Enumerated value representing the status of the entity. See table below. |

### eid_state Enumeration
| Value | Description |
| --- | --- |
| 0 | Entity does not have a valid EID. Calling `cashgrab:util/npe_eid_acquire` will promote an `eid_state` of 0 to a 1. |
| 1 | Entity has a valid EID but cannot be collided with. Entity can be grabbed. |
| 2 | Entity has a valid EID and can be collided with. Entity can be grabbed. |

### Tags
| Tag | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `t_cleanup` | Any entity | W | Tagging an entity with this schedules them for cleanup. |
| `t_no_self_cleanup` | Any entity | W | Entities tagged with this will use a generic cleanup procedure when they are cleaned up. If an entity is not a missile, a timer, or tagged with `t_no_self_cleanup`, cleaning up the entity results in undefined behavior. |

## end_reason Enumeration
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

When various `func_npe_end` functions are called, they are provided with an `end_reason` argument describing the reason why the end function is called. The table below outlines what values 

### Scoreboard Constants
| Name | Scoreboard Objective | Access | Value | Description |
| --- | --- | --- | --- | --- | 
| `NUM_END_REASON_CLEANUP` | `num` | W | 0 | Entity was cleaned up. |
| `NUM_END_REASON_CLEANUP_PLAYER_DEATH` | `num` | W | 1 | Entity was cleaned up from its owner player dying. |
| `NUM_END_REASON_EXPIRE` | `num` | W | 10 | Entity is a missile or timer and its lifetime expired. |
| `NUM_END_REASON_TERRAIN_COLLISION` | `num` | W | 20 | Collided with block terrain. |
| `NUM_END_REASON_ENTITY_COLLISION` | `num` | W | 30 | Collided with an entity. |

## Entity Position and Rotation
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `pos_x_mm` | Any entity | R | Entity NBT data X position, in millimeters. Written to by calling `cashgrab:util/npe_record_position`. |
| `pos_y_mm` | Any entity | R | Entity NBT data Y position, in millimeters. Written to by calling `cashgrab:util/npe_record_position`. |
| `pos_z_mm` | Any entity | R | Entity NBT data Z position, in millimeters. Written to by calling `cashgrab:util/npe_record_position`. |
| `facing_vector_x_mm` | Any entity | R | Written to by calling `cashgrab:util/npe_calc_facing_vector` and is the X component of the facing angle used for executing the function, in millimeters. |
| `facing_vector_y_mm` | Any entity | R | Written to by calling `cashgrab:util/npe_calc_facing_vector` and is the Y component of the facing angle used for executing the function, in millimeters. |
| `facing_vector_z_mm` | Any entity | R | Written to by calling `cashgrab:util/npe_calc_facing_vector` and is the Z component of the facing angle used for executing the function, in millimeters. |
| `facing_vector_yaw_mdeg` | Any entity | R | Written to by calling `cashgrab:util/npe_calc_facing_vector` and is the yaw of the facing angle used for executing the function, in millidegrees. |
| `facing_vector_pitch_mdeg` | Any entity | R | Written to by calling `cashgrab:util/npe_calc_facing_vector` and is the pitch of the facing angle used for executing the function, in millidegrees. |

## Game Objectives
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `coins` | Players | R/W | Coin count. If you modify this value directly, be sure to call `cashgrab:util/pmt_inv_coins_argloader` to update the player's inventory display. |
| `team_id` | Any entity | R/W | ID value of which team the entity is on. This is currently a stub as team gameplay is not a supported feature of `cashgrab`. |

### Scoreboard Constants
| Name | Scoreboard Objective | Access | Value | Description |
| --- | --- | --- | --- | --- | 
| `GOAL` | `coins` | R/W | 100 (by default) | Goal coin count. |
| `ENABLE_COIN_SPILLING` | `num` | R/W | 1 (by default) | Enables coin spilling mechanic. Configured in `cashgrab:runtime_config`. |
| `NUM_COIN_SPILLING_THRESHOLD` | `num` | R | GOAL * 90% | Calculated when `cashgrab:start_game` is called. |
| `NUM_COINSHOWER_EXCHANGE_DIVISOR` | `num` | R/W | 2 (by default) | When a player dies, their `coins` is divided by this number and the coins deducted is deposited in a coin shower. Setting this value to 1 disables the coin shower mechanic. |
| `NUM_COINSHOWER_TARGET_TIME_TICKS` | `num` | R/W | 135 (by default) | Maximum coin shower duration, in ticks. Coin shower dispense period is calculated based on number of coins to dispense to reach this value. |
| `NUM_COINSHOWER_MAX_PERIOD_TICKS` | `num` | R/W | 7 (by default) | Maximum coin shower dispense period, in ticks. |
| `NUM_COINS_PER_COINPLATE` | `num` | R/W | 2 (by default) | Number of coins awarded when player steps on a coin plate. |
| `NUM_COINPLATE_CD_TICKS` | `num` | R/W | 300 (by default) | Length of time before a coin plate regenerates, in ticks. |
| `NUM_GAMESTATE` | `num` | R | See below | Enumerated value that represents the current state of the game. See table below. |

### NUM_GAMESTATE Enumeration
| Value | Description |
| --- | --- |
| 0 | Game is not running. |
| 1 | Game is running. |

## Grabbing
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `eid_grabbed_by` | Any entity | R/W | EID of entity grabbing this entity. |
| `grab_state` | Any entity | R | [Binary-Transitioning State](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#binary-transitioning-states) describing whether this entity is grabbed. |

### Tags
| Tag | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `t_grab_release` | Any entity | W | Entities tagged with this value will be released from a grab if they were grabbed. Tag is automatically removed at end of server tick. |

## Kill Scoring
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

### Tags
| Tag | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `t_score_kill_listener` | Any Marker entity, such as a missile or timer | R/W | If a Marker entity is tagged with this, it is a direct subordinate of a player, and the player owner scores a kill, the function pointer stored in `data.func_npe_score_kill` will be ran as the Marker entity, at its location, and the player owner is tagged with `t_player_owner`. |

## Listenable Events
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

Listenable Events (with prefix `evl_`) are scoreboard objectives that are reset to 0 at the end of every server tick. These events should not be consumed by any listener.

### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `evl_bows` | Players | R | Listenable event for `minecraft.used:minecraft.bow` statistic. |
| `evl_death` | Players | R | Listenable event for `minecraft.custom:minecraft.deaths` statistic. On its own, this scoreboard value can be difficult to use as dealing damage via commands like `cashgrab:util/npe_dmg` can cause players to gain values in this scoreboard objective, which can cause execution order bugs preventing proper death detection. It is recommended to use the `NUM_END_REASON_CLEANUP_PLAYER_DEATH` `end_reason` value for an end function for the most consistent player death detection. |
| `evl_dmg_absorbed` | Players | R | Listenable event for `minecraft.custom:minecraft.damage_absorbed` statistic. |
| `evl_dmg_dealt` | Players | R | Listenable event for `minecraft.custom:minecraft.damage_dealt` statistic. |
| `evl_dmg_taken` | Players | R | Listenable event for `minecraft.custom:minecraft.damage_taken` statistic. |
| `evl_coin_pickup` | Players | R | Listenable event for `minecraft.picked_up:minecraft.gold_nugget` statistic. |
| `evl_crossbows` | Players | R | Listenable event for `minecraft.used:minecraft.crossbow` statistic. |
| `evl_jump` | Players | R | Listenable event for `minecraft.custom:minecraft.jump` statistic. |
| `evl_player_kills` | Players | R | Listenable event for `minecraft.custom:minecraft.player_kills` statistic. |

## Missiles
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

Below are used for missiles.

### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `mis_base_vel_x_mmpt` | Missiles | R/W | X component of a missile's base X velocity, in millimeters per tick. A missile's base velocity excludes the velocity reduction from gravity and represents the vector of its facing direction with a magnitude of its `data.f_speed_mpt` NBT data. |
| `mis_base_vel_y_mmpt` | Missiles | R/W | Y component of a missile's base Y velocity, in millimeters per tick. A missile's base velocity excludes the velocity reduction from gravity and represents the vector of its facing direction with a magnitude of its `data.f_speed_mpt` NBT data. |
| `mis_base_vel_z_mmpt` | Missiles | R/W | Z component of a missile's base Z velocity, in millimeters per tick. A missile's base velocity excludes the velocity reduction from gravity and represents the vector of its facing direction with a magnitude of its `data.f_speed_mpt` NBT data. |
| `mis_func_tick_dyaw_mdeg` | Missiles | R/W | If set during execution of `func_npe_tick`, will adjust the yaw of the missile's travel direction on that server tick, in millidegrees. |
| `mis_func_tick_dpitch_mdeg` | Missiles | R/W | If set during execution of `func_npe_tick`, will adjust the pitch of the missile's travel direction on that server tick, in millidegrees. |
| `mis_lifetime_ticks` | Missiles | R/W | Remaining lifetime of the missile, in ticks. |
| `mis_tracking_target_eid` | Missiles | R/W | When tracking is enabled, the EID of the missile's target. If you set this value immediately after creating the missile, the missile's nearest-angle tracking calculations are skipped in favor of tracking towards the provided target. |

### Tags
| Tag | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `t_invisible` | Missiles | R/W | Prevents missiles from tracking towards entities with the tag. |
| `t_missile_calc_base_vel` | Missiles | W | If applied, schedules missile to recalculate its base velocity. This can be useful if you need to directly alter a missile's trajectory mid-flight, such as modifying its `data.f_speed_mpt` NBT data. |
| `t_missile_has_tracking` | Missiles | R/W | Enables tracking behavior on missiles. |
| `t_missile_has_gravity` | Missiles | R/W | Enables gravity behavior on missiles. |
| `t_missile_init_tracking` | Missiles | W | If applied, schedules missile to recalculate tracking-related parameters based on its current `data.f_tracking_scalar` NBT data. |
| `t_missile_write_vel_to_data` | Missiles | W | If applied, schedules missile to write its velocity scoreboard data to its NBT data, which is what is used to move the missile. |

## Numbers
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

### Scoreboard Constants
| Name | Scoreboard Objective | Access | Value | Description |
| --- | --- | --- | --- | --- | 
| `NUM_ZERO` | `num` | R | 0 | |
| `NUM_ONE` | `num` | R | 1 | |
| `NUM_TWO` | `num` | R | 2 | |
| `NUM_THREE` | `num` | R | 3 | |
| `NUM_NEG_ONE` | `num` | R | -1 | |
| `NUM_TEN` | `num` | R | 10 | |
| `NUM_ONE_HUNDRED` | `num` | R | 100 | |
| `NUM_ONE_THOUSAND` | `num` | R | 1000 | |
| `NUM_360_DEG` | `num` | R | 360 | |
| `NUM_TICKS_PER_SEC` | `num` | R | 20 | Number of server ticks per second. |

## Player Activity State
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

A Player's `activity_state` represents the state of the player within the gameplay loop.

### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `activity_state` | Players | R | State of the player within the gameplay loop. See [Player Activity States](https://github.com/HazilTheNut/cashgrab/wiki/Architecture-Overview#player-activity-states) for more information. |
| `dtm_tutorial_dest_idx` | Players | R | Scoreboard value describing the region of the tutorial the player should be sent to. See the table below. |
| `reinitialize` | Players | W | Debug scoreboard trigger any player can set to reset themselves. Useful for breaking out of softlocks. Treats the player as if they logged out of the server and back in. |

### Tags
| Tag | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `dtm_send_to_lobby` | Players | R/W | Tag issued by the `cashgrab` datapack to instruct the world implementation to teleport the player to the lobby. World implementation must consume this tag. |
| `dtm_send_to_cts` | Players | R/W | Tag issued by the `cashgrab` datapack to instruct the world implementation to teleport the player to the class-and-trinket selection. World implementation must consume this tag. |
| `dtm_send_to_tutorial` | Players | R/W | Tag issued by the `cashgrab` datapack to instruct the world implementation to teleport the player to the appropriate tutorial sequence region depending on their `dtm_tutorial_dest_idx` scoreboard value. World implementation must consume this tag. |

### Tutorial Regions
| `dtm_tutorial_dest_idx` | Region |
| --- | --- |
| 0 | N/A |
| 1 | Intro |
| 2 | Coins Demo |
| 3 | Toss Ability Demo |
| 4 | Crouch Ability Demo |
| 5 | Passive Ability Demo |
| 6 | Trinket Demo |

## Player Input States
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `ps_falling` | Players | R | [Binary-Transitioning State](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#binary-transitioning-states) describing whether the player is in the air. |
| `ps_sneaking` | Players | R | [Binary-Transitioning State](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#binary-transitioning-states) describing whether the player is crouching. |
| `ps_selected_hotbar_slot` | Players | R | Index number of the hotbar slot the player has selected. |

## Player Statistics
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `stat_hp` | Players | R | `health` player statistic. |
| `stat_alive_ticks` | Players | R | `minecraft.custom:minecraft.time_since_death` player statistic. |

## Raycasting
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `rc_steps_remaining` | Any entity | R | Number of steps remaining in a raycast before it expires. Each step of a raycast travels 0.5 meters. This value can be nonzero if the raycast collides with terrain or an entity. |

## Stasis

Stasis is a mechanic that allows entities such as missiles or timers to be frozen in time. Missiles and timers will not tick down their lifetime values while affected by stasis. The following entities have built-in behaviors when applied with stasis:
* Players (nothing occurs)
* Missiles
* Timers
* Any entity included in the `#cashgrab:projectile` entity tag (by default, `#minecraft:arrows`, `minecraft:potion`, `minecraft:item`, `#minecraft:impact_projectiles`)

### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `stasis_state` | Any entity | R | [Binary-Transitioning State](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#binary-transitioning-states) describing whether the entity is being applied with stasis. |

### Tags
| Tag | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `t_stasis` | Any entity | W | Applies stasis to the entity. Stasis is an intentionally volatile state, so you must apply this tag to the entity for every server tick in which you want to hold it in stasis. |
| `t_stasis_immune` | Any entity | R/W | Causes the entity to ignore the effects of stasis. |

## Temporary Values
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

Below are temporary values that can be used for short-term calculations such as loading arguments. These values should be considered invalid after calling any function.

### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `temp_A` | Any entity | R/W | General-purpose temporary variable. |
| `temp_B` | Any entity | R/W | General-purpose temporary variable. |

### Tags
| Tag | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `t_collision_candidate` | Any entity | R | Tag managed by collision filter functions such as those listed under [cashgrab:util/npe_col_detect_entity](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_col_detect_entity). |
| `t_collision_found` | Any entity | R | Tag managed by `cashgrab:util/npe_col_detect_entity`. During the execution of a `func_npe_end` function, these tags should only be valid when `end_reason` is equal to `NUM_END_REASON_ENTITY_COLLISION`. |
| `t_eid_matches` | Any entity | R | Tag managed by EID player-inclusive search functions, such as `cashgrab:util/find_eid_self`, `cashgrab:util/find_eid_owned_by`, or `cashgrab:util/find_eid_grabbed_by`. |

## Timers
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

Below are used for timers.

### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `tmr_lifetime_ticks` | Timers | R/W | Remaining lifetime of timer, in ticks. |
| `tmr_anchor_pos` | Timers | R/W | Anchoring position for timer. For more information, see [cashgrab:util/npe_create_timer](https://github.com/HazilTheNut/cashgrab/wiki/Util-Functions-List#cashgrabutilnpe_create_timer). |

### Tags
| Tag | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `t_invisible` | Any entity | R/W | If an entity is tagged with this, timers anchored on them should not display anything, such as particles that give away their position. |

## Toss Ability
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

Below are used for the Toss ability of each Class.

### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `ability_cd_ms` | Players | R/W | Cooldown of Toss ability remaining, in milliseconds. When refunding cooldown durations, be sure to not reduce this value below 1. | 
| `ability_cd_tickrate` | Players | R/W | Number of milliseconds to remove from `ability_cd_ms` each server tick. |
| `ability_charges` | Players | R/W | Number of ability charges player currently has. If you modify this value, be sure to run `cashgrab:util/pmt_inv_ability_icon_argloader` to update the inventory display. |
| `ability_cfg_cd_ms` | Players | R/W | Configured Toss ability cooldown, in milliseconds. This value can be modified during the `func_pmtl_use_ability` function to modify the cooldown period the ability will start with. |
| `ability_cfg_charges_max` | Players | R/W | Configured number of Toss ability charges. |

## Trinket System
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)

Below are used for the trinket system.

### Scoreboard Objectives
| Scoreboard Objective | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `trinket_charges` | Players | R/W | Number of trinket charges player currently has. Outside of a trinket's `func_pmt_init` function, this value should not be directly modified. |
| `trinket_charges_max` | Players | R/W | Maximum number of trinket charges player can have. Outside of a trinket's `func_pmt_init` function, this value should not be directly modified. |
| `trinket_charges_modify` | Players | W | Set to nonzero to add or remove trinket charges from player (positive values add charges while negative values remove them) and update inventory display. |
| `trinket_cfg_pos` | Players | R | 0 if trinket is Class-Defined, and 1 if it is Fixed Hotbar (always in hotbar.3). |
| `tv_A` | Any entity | R/W | General-use for trinket functions. |
| `tv_B` | Any entity | R/W | General-use for trinket functions. |
| `tv_C` | Any entity | R/W | General-use for trinket functions. |
| `tv_D` | Any entity | R/W | General-use for trinket functions. |

### Tags
| Tag | Rec. Entities | Access | Description |
| --- | --- | --- | --- |
| `t_trinket_force_hotbar` | Players | R/W | When applied, forces trinket to display on hotbar.3. This tag is removed prior to running a class's `func_pmt_init` function. |
| `t_trinket_replenish` | Players | W | When applied, replenishes equipped trinket to its maximum value and updates inventory display. |
| `t_trinket_revoke` | Players | W | When applied, removes all charges from equipped trinket and updates inventory display. |


