# getNearbyVehicles

Gets all vehicles within the specified distance.

**Parameters:**

* `coords` (vector3, optional): The coordinates to search from. Defaults to player's current position.
* `distance` (number, optional): Maximum search distance in units. Defaults to 25.0.

**Returns:**

* `vehicles` (table): Array of tables containing `{vehicle = entity, distance = number}`, or empty table if none found

**Example:**

```lua
local nearbyVehicles = ps.getNearbyVehicles()
for i, vehicleData in ipairs(nearbyVehicles) do
    local model = GetDisplayNameFromVehicleModel(GetEntityModel(vehicleData.vehicle))
    print("Vehicle: " .. model .. " at distance: " .. vehicleData.distance)
end
```
