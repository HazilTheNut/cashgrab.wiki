## Overview
`cashgrab:load` lists all commonly-usable scoreboard values. Any scoreboard with a double underscore (`__`) prefix are intended to be privately available only to the core framework. Reading or writing from those values may cause unsupported behaviors, and thus they will not be covered here.

Scoreboard objectives, scoreboard constants, and related tags are grouped together as follows:
* [Class Variables](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#class-variables)
* [Consumable Events](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#consumable-events)
* [EID System](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#eid-system)
* [end_reason Enumeration](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#end_reason-enumeration)
* [Entity Position and Rotation](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#entity-position-and-rotation)
* [Game Objectives](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#game-objectives)
* [Grabbing](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#grabbing)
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
| `cv_A` | Players | R/W | General-use for class functions. |
| `cv_B` | Players | R/W | General-use for class functions. |
| `cv_C` | Players | R/W | General-use for class functions. |
| `cv_D` | Players | R/W | General-use for class functions. |
| `cv_E` | Players | R/W | General-use for class functions. |
| `cv_F` | Players | R/W | General-use for class functions. |
| `cv_G` | Players | R/W | General-use for class functions. |
| `cv_H` | Players | R/W | General-use for class functions. |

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
| `reinitialize` | Players | W | Debug scoreboard trigger any player can set to reset themselves. Useful for breaking out of softlocks. |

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
mis_lifetime_ticks
mis_func_tick_dyaw_mdeg
mis_func_tick_dpitch_mdeg

t_missile_calc_base_vel
t_missile_has_tracking

t_missile_has_gravity
t_missile_write_vel_to_data

## Numbers
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
NUM_ZERO
NUM_ONE
NUM_TWO
NUM_THREE
NUM_NEG_ONE
NUM_TEN
NUM_ONE_HUNDRED
NUM_ONE_THOUSAND
NUM_360_DEG
NUM_TICKS_PER_SEC

## Player Activity State
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
activity_state
reinitialize

dtm_send_to_lobby
dtm_send_to_cts

## Player Input States
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
ps_falling
ps_sneaking
ps_selected_hotbar_slot

## Player Statistics
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
stat_hp
stat_alive_ticks

## Raycasting
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
rc_steps_remaining

## Stasis
stasis_state

t_stasis
t_stasis_immune

## Temporary Values
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
temp_A
temp_B

## Timers
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
tmr_lifetime_ticks
tmr_anchor_pos

## Toss Ability
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
ability_cfg_cd_ms
ability_cd_ms
ability_cd_tickrate
ability_cd_display_secs
ability_cfg_charges_max
ability_charges

## Trinket System
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
trinket_charges
trinket_charges_max
trinket_charges_modify

t_trinket_force_hotbar
t_trinket_replenish
t_trinket_revoke


