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
coins
team_id

GOAL
NUM_COIN_SPILLING_THRESHOLD
NUM_COINSHOWER_EXCHANGE_DIVISOR
NUM_COINSHOWER_TARGET_TIME_TICKS
NUM_COINSHOWER_MAX_PERIOD_TICKS
NUM_COINS_PER_COINPLATE
NUM_COINPLATE_CD_TICKS
NUM_GAMESTATE

## Grabbing
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
eid_grabbed_by
grab_state

t_grab_release

## Listenable Events
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
evl_death
evl_player_kills
evl_jump
evl_dmg_absorbed
evl_dmg_dealt
evl_dmg_taken
evl_coin_pickup
evl_crossbows
evl_bows

## Missiles
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
mis_lifetime_ticks
mis_func_tick_dyaw_mdeg
mis_func_tick_dpitch_mdeg

t_missile_has_tracking
t_missile_init_tracking
t_missile_calc_base_vel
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


