# destroyAllTargets

**Description**

Removes all active zones created by this system across all resources.

**Parameters**

* None

**Return Value**

* None

**Example Use Case**

```lua
AddEventHandler('onResourceStop', function(resourceName)
    if resourceName == GetCurrentResourceName() then
        ps.destroyAllTargets()
    end
end)
```
