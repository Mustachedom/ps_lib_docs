# addMoney

Adds money to a player's account.

**Parameters:**

* `source` (number): Player server ID
* `type` (string, optional): Money type ('cash', 'bank', 'crypto') - default: 'cash'
* `amount` (number, optional): Amount to add - default: 0
* `reason` (string, optional): Reason for transaction

**Returns:**

* `boolean`: Always returns true

**Example:**

```lua
ps.addMoney(source, 'bank', 5000, 'Job payment')
```
