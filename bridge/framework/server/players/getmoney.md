# getMoney

Gets the money amount from a player's account.

**Parameters:**

* `source` (number): Player server ID
* `type` (string, optional): Money type - default: 'cash'

**Returns:**

* `number`: Money amount

**Example:**

```lua
local cashAmount = ps.getMoney(source, 'cash')
print("Player has $" .. cashAmount .. " cash")
```

