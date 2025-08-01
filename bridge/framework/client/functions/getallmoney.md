# getAllMoney

**Description**

Returns a list of all money types and amounts.

**Parameters**

* None

**Return Value**

* Returns an array of tables like `{ name = 'cash', amount = 500 }`.

**Example Use Case**

```lua
for _, money in ipairs(ps.getAllMoney()) do
    print(money.name .. ": $" .. money.amount)
end
```
