# getGangGradeName

**Description**

Returns the name of the player’s current gang grade (e.g., `"recruit"`, `"enforcer"`).

**Parameters**

* `source` (number): The player's server-side source ID.

**Return Value**

* Returns the grade name as a string.
* Returns `nil` if the player has no gang or no grade info.

**Example Use Case**

```lua
local gradeName = ps.getGangGradeName(source)
print("Gang Grade Name: " .. (gradeName or "None"))
```
