This mod makes several fixes to hand leveling animations when other scoring calculatons (such as Glop) are used. These fixes are also found in [Steamodded PR #1026](/Steamodded/smods/pull/1026) and will be removed from this mod when/if the pull request is merged.

To make these fixes:
- The following functions are added: (*func/funcs.lua*)
  - `Glop_f.scoring_parameter_is_upgradeable`
  - `Glop_f.start_level_up_hand_animation`
  - `Glop_f.level_up_hand_animation`
  - `Glop_f.end_level_up_hand_animation`
- Hooks to the following functions are added: (*func/hooks.lua*)
  - `level_up_hand` (OVERRIDE)
  - `Card:use_consumeable`
- The following vanilla objects have their ownership taken: (*func/ownership.lua*)
  - Orbital Tag, Tag
  - Black Hole, Spectral Card
  - Burnt Joker, Joker
- The following functions are patched: (*lovely/lovely.toml*)
  - `update_hand_text`
  - `SMODS.refresh_score_UI_list`