---
description: Returns specific job data for the given key.
---

# getJobData

**Description**

Fetches a specific job-related value by key (e.g., grade, department).

**Parameters**

* `data` (string): Key to fetch from job data.

**Return Value**

* Returns the value associated with the key.

**Example Use Case**

```lua
local dept = ps.getJobData("department")
print("Department: " .. dept)
```
