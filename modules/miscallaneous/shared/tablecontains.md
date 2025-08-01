# tableContains

Checks if a table contains a specific value.

**Parameters:**

* `tab` (table): Table to search in
* `value` (any): Value to search for

**Returns:**

* `found` (boolean): `true` if value exists in table, `false` otherwise

**Example:**

```lua
-- Check if player has permission
local permissions = {"admin", "moderator", "vip"}
local hasAdmin = ps.tableContains(permissions, "admin")
-- Result: true

-- Check allowed vehicles
local allowedVehicles = {"adder", "zentorno", "sultan"}
local canSpawn = ps.tableContains(allowedVehicles, "adder")
-- Result: true

-- Check job names
local jobs = {"police", "ambulance", "mechanic"}
local isValidJob = ps.tableContains(jobs, "taxi")
-- Result: false
```
