# getPlayerData

**escription**

Returns the player's full data table including job, metadata, character info, etc.

**Parameters**

* None

**Return Value**

* Returns a table containing all player data (`job`, `charinfo`, `metadata`, etc.)

**Example Use Case**

```lua
local pData = ps.getPlayerData()
print("Player Job: " .. pData.job.name)
```
