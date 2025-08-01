# getJobGrade

**ps.getJobGrade(source)**

Returns the complete job grade object.

**Parameters:**

* `source` (number): Player server ID

**Returns:**

* `table`: Grade object with level, name, payment

```lua
local grade = ps.getJobGrade(source)
print("Grade Level: " .. grade.level)
```

