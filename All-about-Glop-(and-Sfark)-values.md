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

# Calculation keys that cause Glop increase
Glop increases by 0.01 (or whatever `G.GAME.kali_glop_increase_from_calc_keys` is set to) after each increase of chips/mult/glop. Other scoring parameters - or specifically *calculation keys* - can cause this increase if they are added to the following <u>set tables</u>:
- `Potassium.calc_keys.additive` (e.g. `chips`, `mult`)
- `Potassium.calc_keys.multiplicative` (e.g. `xchips`, `xmult`)
- `Potassium.calc_keys.exponential` (e.g. `echips`, `emult`)
- `Potassium.calc_keys.hyperoperative`
- `Potassium.calc_keys.all`

As these are <u>set tables</u>, adding an entry to these tables requires setting a key to be `true`. For example, `Potassium.calc_keys.additive["chips"] = true`. Do not use `table.insert`, this does not count as adding to a set.

Calculation keys that correspond to value scaling of certain growth types are added to their corresponding table, and also the "all" table.

These tables are also used in the Glop edition's effect, which gives Glop of a lower operation whenever a Joker gives chips, mult, or glop of a certain operation:

- Addition -> "Weak addition" (Adding the normalized [significand](https://en.wikipedia.org/wiki/Significand) of a number)
  - Example: +1242 Mult -> +1.242 Glop
- Multiplication -> Addition
- Exponentiation -> Multiplication
- Tetration and higher hyperoperations -> Exponentiation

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

# Regarding permanent glop (Metaglop)
This remake of Potassium does not feature permanent glop (called "metaglop" in the remake) via Glopway, as its metaprogression nature was largely a joke-y feature.

Regardless, if you wish to use the mechanic for whatever reason, permanent glop can be increased per save via the function `Glop_f.increase_metaglop(number)`; all hands are updated in the current and future runs accordingly. Metaglop is saved in the profile parameter `G.PROFILES[G.SETTINGS.profile].metaglop`, but the shorthand `Glop_f.get_metaglop()` can be used to retrive that data.