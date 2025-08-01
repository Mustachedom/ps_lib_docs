# getGangGrade

Returns the gang grade object.

**Parameters:**

* `source` (number): Player server ID

**Returns:**

* `table`: Gang grade object

**Example Use Case**

```lua
local grade = ps.getGangGrade(source)
if grade then
    print("Gang Grade Name: " .. grade.name)
end
```
