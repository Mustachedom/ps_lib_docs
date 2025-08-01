# getLabel

**Description**

Returns the label of an item from  shared items.

**Parameters**

* `item` (string): The name/key of the item (e.g., `"lockpick"`).

**Return Value**

* Returns the item’s label (e.g., `"Lockpick"`).
* Returns `'Missing Item'` if the item doesn’t exist.

**Example Use Case**

```lua
local itemName = ps.getLabel("taser")
print("Item Label: " .. itemName)
```
