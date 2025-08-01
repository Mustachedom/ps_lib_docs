# getAllGangs

**Description**

Returns a list of all available gang names from QBCore's shared gang table.

**Parameters**

* None

**Return Value**

* Returns a table containing all gang names (strings) defined in `QBCore.Shared.Gangs`.

**Example Use Case**

```lua
local gangs = ps.getAllGangs()
for _, gangName in ipairs(gangs) do
    print("Available Gang: " .. gangName)
end
```
