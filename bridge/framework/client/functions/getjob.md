# getJob

**Description**

Returns the player's full job table.

**Parameters**

* None

**Return Value**

* Returns a table containing job info (`name`, `type`, `onduty`, `isboss`, etc.)

**Example Use Case**

```lua
local job = ps.getJob()
print("Job Type: " .. job.type)
```
