---
description: returns a specific metadata value
---

# getMetadata

**Parameters**

* `source` (number): The player's server-side source ID.
* `info` (string): The metadata key to retrieve (e.g. `"thirst"`, `"hunger"`).

**Returns:**

* `any`: Metadata value

examples

```lua
local thirst = ps.getMetadata(source, 'thirst')
local hunger = ps.getMetadata(source, 'hunger')
ps.debug(thirst, hunger)
```

will print something like\


```lua
1: 94.23
2: 53.63
```

