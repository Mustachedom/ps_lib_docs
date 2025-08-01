# getPlayer

Returns the local player’s ped ID.

**Parameters**

* None

**Return Value**

* Returns the local player's `PedId()`.

**Example Use Case**

```lua
local ped = ps.getPlayer()
TaskStartScenarioAtPosition(ped, "PROP_HUMAN_ATM", 0, 0, 0, 0, -1, true, true)
```
