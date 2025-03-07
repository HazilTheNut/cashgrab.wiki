## Overview
Plugin datapacks can be created to add new content to cashgrab. The `cashgrab_ex` datapack is an example plugin datapack that you can use as a template for your own. The file and folder structure of a plugin datapack looks like the following:
* (plugin datapack name)
  * pack.mcmeta
  * data
    * cashgrab
      * tags
        * function
          * gt_game_end.json (optional)
          * gt_game_start.json (optional)
          * gt_load_post.json (optional)
          * gt_tick_post.json (optional)
          * gt_tick_prior.json (optional)
          * pmt_tick_post.json (optional)
          * pmt_tick_prior.json (optional)
    * (plugin datapack name)
      * function
        * (your function files here; I would recommend creating subfolders here to organize your function files)
        * (classes)
          * ...
        * (trinkets)
          * ...
        * (etc.)

Cashgrab defines seven function tags as points of entry for plugin datapacks: `#cashgrab:gt_game_end`, `#cashgrab:gt_game_start`, `#cashgrab:gt_load_post`, `#cashgrab:gt_tick_post`, `#cashgrab:gt_tick_prior`, `#cashgrab:pmt_tick_post`, and `#cashgrab:pmt_tick_prior`, which are described below.

## #gt_load_post
`#cashgrab:gt_load_post` is ran near the end of when `cashgrab` finishes loading. This is the intended location where you can provide class and trinket data to the framework, enabling players to select them when in CTS.

For more information on adding class data during `#cashgrab:gt_load_post`, see [Creating a Class](https://github.com/HazilTheNut/cashgrab/wiki/Creating-a-Class).

For more information on adding trinket data during `#cashgrab:gt_load_post`, see [Creating a Trinket](https://github.com/HazilTheNut/cashgrab/wiki/Creating-a-Trinket).

## #gt_game_start and #gt_game_end
`#cashgrab:gt_game_start` is ran when a game of Cash Grab Arena starts (during the execution of `cashgrab:start_game`) but before `NUM_GAMESTATE`'s `num` scoreboard objective has been modified.

`#cashgrab:gt_game_end` is ran when a game of Cash Grab Arena ends (during the execution of `cashgrab:end_game`), after all of the cleanup handled by the core framework has occurred, but before `NUM_GAMESTATE`'s `num` scoreboard objective has been modified.

Usage of both `#cashgrab:gt_game_start` and `#cashgrab:gt_game_end` is intended for creating worlds that implement `cashgrab`. The `cgaw` datapack is an example of a world implementation of `cashgrab`.

## #gt_tick_prior, #gt_tick_post, #pmt_tick_prior, and #pmt_tick_post
`#cashgrab:gt_tick_post`, `#cashgrab:gt_tick_prior`, `#cashgrab:pmt_tick_post`, and `#cashgrab:pmt_tick_prior` are additional function tags provided for more advanced extension of the game framework. For more information on where these functions are called, see [Execution Order](https://github.com/HazilTheNut/cashgrab/wiki/Architecture-Overview#execution-order).