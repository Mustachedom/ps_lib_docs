# callback

**Description**

Triggers a callback to the server

**Parameters**

* `name` (string): The unique identifier of the zone to remove.
* `...`  (any): any data needed to be sent

**Return Value**

* Any

**Example Use Case**

```lua
-- for client sided callback triggers

local timeWorked = ps.callback('getTimeWorked', "data1", 'data2')
print(timeWorked)

-- for server sided callback triggers

local timeWorked = ps.callback('getTimeWorked', source, "data1", 'data2')
print(timeWorked)
```
