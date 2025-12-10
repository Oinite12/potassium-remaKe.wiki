Jokers that can evolve with Ambrosia (Banana-themed evolutions) can be implemented by adding a key-value pair to the table `Potassium.banana_evolutions` (which needs to [exist](../Making-global-tables-existent) first), where the key is the key of the initial Joker, and the value is the key of the evolved Joker. For example:
```lua
Potassium.banana_evolutions["j_joker"] = "j_example_gloptastic"
```

A similar procedure is performed with Jokers that can evolve with Substance (Glop-themed evolutions), though the table `Potassium.glop_evolutions` is used instead. By default, <u>all</u> Legendary Jokers are added to this table. To opt a Legendary Joker out of the table, set the property `kali_exclude_glop_evolution` to be `true`. For example:

```lua
SMODS.Joker {
  key = "mu",
  rarity = 4,
  kali_exclude_glop_evolution = true,
  ...
}
```