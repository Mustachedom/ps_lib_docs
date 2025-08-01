# getJob

Returns the complete job object for the given source.

**Parameters:**

* `source` (number): Player server ID

**Returns:**

* `table`: Job object with name, grade, payment, etc.

**Example:**

```lua
local job = ps.getJob(source)
print("Job:", job.name, "Grade:", job.grade.name)
```
