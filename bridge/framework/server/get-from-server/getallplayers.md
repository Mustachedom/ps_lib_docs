# getAllPlayers

Gets nearby players within a distance.

**Parameters:**

* `source` (number): Player server ID
* `distance` (number, optional): Search distance - default: 10.0

**Returns:**

* `table`: Array of nearby player data

```lua
for k, v in pairs (ps.getAllPlayers()) do 
   print(k,v)
end

```
