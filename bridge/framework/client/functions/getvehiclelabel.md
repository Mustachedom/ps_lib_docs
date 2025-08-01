# getVehicleLabel

**Description**

Returns the label/name of a vehicle based on its model hash or name.

**Parameters**

* `model` (number or string): Model hash or name.

**Return Value**

* Returns the vehicle name from QBCore or the default game label.

**Example Use Case**

```lua
local vehModel = GetEntityModel(GetVehiclePedIsIn(PlayerPedId(), false))
print("Vehicle: " .. ps.getVehicleLabel(vehModel))
```
