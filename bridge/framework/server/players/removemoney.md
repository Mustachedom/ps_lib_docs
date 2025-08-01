# removeMoney

Removes money from a player's account.

**Parameters:**

* `source` (number): Player server ID
* `type` (string, optional): Money type - default: 'cash'
* `amount` (number, optional): Amount to remove - default: 0
* `reason` (string, optional): Reason for transaction

**Returns:**

* `boolean`: True if successful, false if insufficient funds

**Example:**

```lua
if ps.removeMoney(source, 'cash', 100, 'Purchase item') then
    print("Payment successful")
else
    print("Insufficient funds")
end
```
