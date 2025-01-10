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
cv_A
cv_B
cv_C
cv_D
cv_E
cv_F
cv_G
cv_H

## Consumable Events
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
evc_maps
evc_xpbottles
evc_snowballs
evc_eggs
evc_gold_axe_break
evc_potions
evc_splash_potions

## EID System
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
eid_self
eid_owner
eid_compare
eid_state

## end_reason Enumeration
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
NUM_END_REASON_CLEANUP
NUM_END_REASON_CLEANUP_PLAYER_DEATH
NUM_END_REASON_EXPIRE
NUM_END_REASON_TERRAIN_COLLISION
NUM_END_REASON_ENTITY_COLLISION

## Entity Position and Rotation
[[Back to Top]](https://github.com/HazilTheNut/cashgrab/wiki/Notable-Scoreboard-Values-and-Tags#overview)
pos_x_mm
pos_y_mm
pos_z_mm
facing_vector_x_mm
facing_vector_y_mm
facing_vector_z_mm
facing_vector_yaw_mdeg
facing_vector_pitch_mdeg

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


