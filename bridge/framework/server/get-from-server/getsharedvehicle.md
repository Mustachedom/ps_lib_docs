# getSharedVehicle

Gets shared vehicle data by model.

**Parameters:**

* `model` (string): Vehicle model name

**Returns:**

* `table|nil`: Vehicle data or nil if not found



```lua
local vehicleExists = ps.getSharedVehicle('asbo')
print(vehicleExists.price)
```
