# getNearbyPed

Gets all peds within the specified distance.

**Parameters:**

* `coords` (vector3, optional): The coordinates to search from. Defaults to player's current position.
* `distance` (number, optional): Maximum search distance in units. Defaults to 25.0.

**Returns:**

* `peds` (table): Array of tables containing `{ped = entity, distance = number}`, or empty table if none found

**Example:**

```lua
local nearbyPeds = ps.getNearbyPed(nil, 30.0)
for i, pedData in ipairs(nearbyPeds) do
    print("Ped " .. i .. " at distance: " .. pedData.distance)
end
```
