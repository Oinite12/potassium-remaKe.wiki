This is a general concept in cross-mod development.

Most mods typically create a global table that is referred to across the mod. Sometimes other mods may add to this table, but the table needs to exist first, which is not always the case if mod priorities differ. Additionally, one must be careful to not accidentally override a mod table.

To make a global table existent, first check if the table exists in some variable; if it does not, make the table. This should be done, even in the "canonical" mod that primarily uses this table.
```lua
if not Potassium then
  Potassium = {}
end
```
A more compact version of this code is:
```lua
Potassium = Potassium or {}
```

For the sake of brevity throughout this wiki, when documentation mentions making a table-in-a-table existent, it typically means making the parent table (which is global) existent before making the nested table existent:
```lua
-- "Make Potassium.example_table existent"
Potassium = Potassium or {}
Potassium.example_table = Potassium.example_table or {}

-- "Make Potassium.example_table.some_keys existent"
Potassium = Potassium or {}
Potassium.example_table = Potassium.example_table or {}
Potassium.example_table.some_keys = Potassium.example_table.some_keys or {}
```