# getNearbyPlayers

Gets nearby players within a distance.

**Parameters:**

* `source` (number): Player server ID
* `distance` (number, optional): Search distance - default: 10.0

**Returns:**

* `table`: Array of nearby player data

**Example:**

```lua
local nearbyPlayers = ps.getNearbyPlayers(source, 5.0)
for _, player in pairs(nearbyPlayers) do
    print("Nearby player:", player.label)
end
```
