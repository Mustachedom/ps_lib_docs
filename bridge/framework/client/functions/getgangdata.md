---
description: Returns specific gang data for the given key.
---

# getGangData

**Description**

Fetches specific data from the gang table using a key.

**Parameters**

* `data` (string): Key to fetch from gang data.

**Return Value**

* Returns the value associated with the key.

**Example Use Case**

```lua
local rank = ps.getGangData("grade")
print("Gang Grade: " .. tostring(rank))
```
