# getGangName

Returns the gang name for the given source.

**Parameters:**

* `source` (number): Player server ID

**Returns:**

* `string`: Gang name

**Example Use Case**

```lua
local gangName = ps.getGangName(source)
print("Player Gang: " .. (gangName or "None"))
```
