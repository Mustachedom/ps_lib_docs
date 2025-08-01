---
description: returns all the player data
---

# getPlayerData

**Description**

Returns the full PlayerData table for a player using their source ID.

**Parameters**

* `source` (number): The player's server-side source ID.

**Returns:**

* `table`: Complete PlayerData object

**Example Use Case**

```lua
local pdata = ps.getPlayerData(source)
```

examples

```lua
local pdata = ps.getPlayerData(source)

ps.debug(pdata.thirst, pdata.hunger, pdata.licenses)
```

will print something like this\


```lua
1: 97.35
2: 78.24
3: [{"driver":true, "weapon":false}]
```
