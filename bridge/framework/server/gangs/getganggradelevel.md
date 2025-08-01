# getGangGradeLevel

Returns the gang grade level.

**Parameters:**

* `source` (number): Player server ID

**Returns:**

* `number`: Gang grade level

**Example Use Case**

```lua
local level = ps.getGangGradeLevel(source)
print("Gang Grade Level: " .. (level or "N/A"))
```
