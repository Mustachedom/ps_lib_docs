# getSharedVehicleData

Gets specific shared vehicle data.

**Parameters:**

* `model` (string): Vehicle model name
* `dataType` (string): Data type to retrieve

**Returns:**

* `any|nil`: Requested data or nil

**Example:**

```lua
local vehicleName = ps.getSharedVehicleData('adder', 'name')
local vehiclePrice = ps.getSharedVehicleData('adder', 'price')
```
