# getJobData

Fetches a specific job-related value from the player's job table (e.g., department, grade, payment).

**Parameters**

* `source` (number): The player's server-side source ID.
* `data` (string): The job data key to retrieve (e.g. `"grade"`, `"label"`).

**Example Use Case**

```lua
local label= ps.getJobData(source, "label")
print("label: " .. label)
```
