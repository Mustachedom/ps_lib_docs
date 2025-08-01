# getMoneyData

**Description**

Returns the player's full money table.

**Parameters**

* None

**Return Value**

* Returns a table containing all money types (`cash`, `bank`, `crypto`).

**Example Use Case**

```lua
local money = ps.getMoneyData()
print("Cash: " .. money.cash)
```
