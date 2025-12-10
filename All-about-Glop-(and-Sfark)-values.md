# Changing Glop and Sfark
Much like Chips and Mult, Glop can be increased by adding a key-value pair to the calculate function's return table, like as follows:
```lua
calculate = function(self, card, context)
  if (conditional) then
    ...
    return {glop = 2}
  end
end
```
The following calculation keys for glop are recognized by the mod:
- `glop` - additive increase
- `xglop` - multiplicative increase
- `eglop` - exponential increase
- `eq_glop` - set glop directly to value

Sfark can be increased similarly and has a similar set of calculation keys to Glop, however the scoring calculation needs to be set to Sfark (`SMODS.set_scoring_calculation('kali_sfark')`) for effects to occur.

The message for all of these calculation keys can also be changed with the parameter `[calculation key]_message` (for example, `glop_message`).

# Bonus Glop and Sfark values for playing cards
Playing cards can also hold the following permanent bonuses in their ability table:
| (Corresponding calculation key) | On-play, non-copyable | On-held, non-copyable | On-play, permanent | On-held, permanent |
| - | - | - | - | - |
| glop | `kali_glop` | `kali_h_glop` | `kali_perma_glop` | `kali_perma_h_glop` |
| xglop | `kali_x_glop` | `kali_h_x_glop` | `kali_perma_x_glop` | `kali_perma_h_x_glop` |
| eglop | `kali_exp_glop` | `kali_h_exp_glop` | `kali_perma_exp_glop` | `kali_perma_h_exp_glop` |
| sfark | `kali_sfark` | `kali_h_sfark` | `kali_perma_sfark` | `kali_perma_h_sfark` |
| xsfark | `kali_x_sfark` | `kali_h_x_sfark` | `kali_perma_x_sfark` | `kali_perma_h_x_sfark` |
| esfark | `kali_exp_sfark` | `kali_h_exp_sfark` | `kali_perma_exp_sfark` | `kali_perma_h_exp_sfark` |