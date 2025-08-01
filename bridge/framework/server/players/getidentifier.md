# getIdentifier

Returns the citizen identifier for the given source.

**Parameters:**

* `source` (number): Player server ID

**Returns:**

* `string|nil`: Citizen ID or nil if not found

**Example:**

```lua
local citizenId = ps.getIdentifier(source)
print("Citizen ID:", citizenId)
```
