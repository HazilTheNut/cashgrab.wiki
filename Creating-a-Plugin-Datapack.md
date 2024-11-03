## Overview
Plugin datapacks can be created to add new content to cashgrab. The file and folder structure of a plugin datapack looks like the following:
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

Cashgrab defines seven function tags as points of entry for plugin datapacks: `#gt_game_end`, `#gt_game_start`, `#gt_load_post`, `#gt_tick_post`, `#gt_tick_prior`, `#pmt_tick_post`, `#pmt_tick_prior`, which are described below.

### gt_game_end
`#gt_game_end` is ran when a game of Cash Grab Arena ends (during the execution of `cashgrab:end_game`), after all of the cleanup handled by the core framework has occurred, but before `NUM_GAMESTATE`'s `num` scoreboard objective has been modified.

### gt_game_start
`#gt_game_start` is ran when a game of Cash Grab Arena starts (during the execution of `cashgrab:start_game`) but before `NUM_GAMESTATE`'s `num` scoreboard objective has been modified.