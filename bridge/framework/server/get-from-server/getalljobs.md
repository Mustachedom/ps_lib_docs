# getAllJobs

**Description**

Returns a list of all available job names from shared job table.

**Parameters**

* None

**Return Value**

* Returns a table containing all job names (strings) defined

**Example Use Case**

```lua
local jobs = ps.getAllJobs()
for _, jobName in ipairs(jobs) do
    print("Available Job: " .. jobName)
end
```

