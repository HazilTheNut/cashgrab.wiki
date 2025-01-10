## Overview
`cashgrab:load` lists all commonly-usable scoreboard values. Any scoreboard with a double underscore (`__`) prefix are intended to be privately available only to the core framework. Reading or writing from those values may cause unsupported behaviors, and thus they will not be covered here.

Scoreboard objectives, scoreboard constants, and related tags are grouped together as follows:
* a
* b
* etc

Some of these values are listed as "R/W" which can be both read from and written to, while values only listed as "R" should only be read from.

## Class Variables
cv_A
cv_B
cv_C
cv_D
cv_E
cv_F
cv_G
cv_H

## Consumable Events
evc_maps
evc_xpbottles
evc_snowballs
evc_eggs
evc_gold_axe_break
evc_potions
evc_splash_potions

## EID System
eid_self
eid_owner
eid_compare
eid_state

## end_reason Enumeration
NUM_END_REASON_CLEANUP
NUM_END_REASON_CLEANUP_PLAYER_DEATH
NUM_END_REASON_EXPIRE
NUM_END_REASON_TERRAIN_COLLISION
NUM_END_REASON_ENTITY_COLLISION

## Entity Position and Rotation
pos_x_mm
pos_y_mm
pos_z_mm
facing_vector_x_mm
facing_vector_y_mm
facing_vector_z_mm
facing_vector_yaw_mdeg
facing_vector_pitch_mdeg

## Game Objectives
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
eid_grabbed_by
grab_state

t_grab_release

## Listenable Events
evl_death
evl_player_kills
evl_jump
evl_dmg_absorbed
evl_dmg_dealt
evl_dmg_taken
evl_coin_pickup
evl_crossbows
evl_bows

## Missile Variables
mis_lifetime_ticks
mis_func_tick_dyaw_mdeg
mis_func_tick_dpitch_mdeg

t_missile_has_tracking
t_missile_init_tracking
t_missile_calc_base_vel
t_missile_has_gravity
t_missile_write_vel_to_data

## Numbers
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
activity_state
reinitialize

dtm_send_to_lobby
dtm_send_to_cts

## Player Input States
ps_falling
ps_sneaking
ps_selected_hotbar_slot

## Player Statistics
stat_hp
stat_alive_ticks

## Raycasting
rc_steps_remaining

## Stasis
stasis_state

t_stasis
t_stasis_immune

## Temporary Values
temp_A
temp_B

## Timers
tmr_lifetime_ticks
tmr_anchor_pos

## Toss Ability
ability_cfg_cd_ms
ability_cd_ms
ability_cd_tickrate
ability_cd_display_secs
ability_cfg_charges_max
ability_charges

## Trinket System
trinket_charges
trinket_charges_max
trinket_charges_modify

t_trinket_force_hotbar
t_trinket_replenish
t_trinket_revoke


