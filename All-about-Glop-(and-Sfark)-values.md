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
The following calculation keys for Glop are recognized by the mod:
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

# More Glop/Sfark calculation keys
By adding to the tables `Potassium.key_effects.kali_glop` and `Potassium.key_effects.kali_sfark`, one may very easily add more calculation keys that modify glop or sfark in an atypical manner.

To do so, first [make `Potassium.key_effects.kali_glop` and/or `Potassium.key_effects.kali_sfark` existent](../Making-global-tables-existent). In either table, add a key-value pair, with the key being the calculation key, and the value being a function of the following format:
```lua
function (current --[[NUMBER]], amount --[[NUMBER]])
  -- any additional code
  return {
    identity = NUMBER,
    apply = NUMBER,
    message_key = STRING, --[[optional; key in localization.misc.v_dictionary]]
    message_text = STRING, --[[either variable for message_key, or just the text itself]]
    sound = STRING --[[optional; key of sound]]
  }
end
```
where `current` is the current value of Glop or Sfark, and `amount` is the value given in a calculate function's return table (i.e. `return {glop = 1}`).

`apply` may require both `current` and `amount`; notationally it should describe what is occurring to `current`. For example, the `apply` for the calculation key `glop` is `current + amount`, which is saying that `amount` is being added to the `current` value. This format is primarily for readability purposes.

`identity` refers to the identity element of the calculation key, or the exact value that, when attempted to be applied to the scoring parameter, results in effectively nothing happening. For example, `glop` has an identity of 0 (since adding 0 does nothing), but `xglop` has an identity of 1 (since multiplying by 1 does nothing).