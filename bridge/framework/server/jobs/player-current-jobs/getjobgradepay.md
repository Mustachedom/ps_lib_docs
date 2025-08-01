# getJobGradePay

Returns the job grade payment amount.

**Parameters:**

* `source` (number): Player server ID

**Returns:**

* `number`: Payment amount

```lua
local salary = ps.getJobGradePay(source)
print("Weekly Salary: $" .. salary)
```
