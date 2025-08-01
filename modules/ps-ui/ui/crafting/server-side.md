# server side



Registers a new crafting location with recipes and configuration.

**Parameters:**

* `data` (table): Crafting configuration object containing:
  * `loc` (table): Array of location objects with coordinates and checks
  * `recipes` (table): Recipe definitions with items, amounts, and requirements
  * `checks` (table, optional): Access restrictions (job, gang, items, citizenid)
  * `targetData` (table, optional): Target system configuration

**Returns:**

* None

**Export:**

* `exports['ps-lib']:registerCrafter(data)`

### Configuration Structure

#### Basic Crafting Location

```lua
local craftingData = {
    loc = {
        {
            loc = vector3(-819.71, -859.37, 20.71),
            checks = {} -- Location-specific restrictions
        }
    },
    recipes = {
        lockpick = {
            amount = 1,
            time = 5000,
            anim = 'uncuff',
            recipe = {
                steel = 2,
                iron = 1
            }
        }
    },
    checks = { -- Global restrictions for this crafter
        job = {'police', 'mechanic'},
    },
    targetData = {
        size = {
            height = 1.0,
            width = 1.0,
            length = 1.0,
            rotation = 180.0
        },
        label = 'Open Crafting',
        icon = 'fa-solid fa-hammer'
    }
}

exports['ps-lib']:registerCrafter(craftingData)
```

### Recipe Configuration

#### Recipe Properties

* `KEY VALUE (item name)`
* `amount` (number, optional): Number of items to give. Default: 1
* `time` (number, optional): Crafting time in milliseconds. Default: 5000
* `anim` (string, optional): Animation/emote to play. Default: 'uncuff'
* `recipe` (table, optional): Required items and amounts. Default: {} (free craft)
* `minigame` (table, optional): Minigame configuration

Example\


<pre><code>lockpick = {
   amount = 1, 
   recipe = { -- or recipe = {} for free craft
     steel = 1,
     iron = 2,
   },
   anim = 'uncuff',
   time = 3000,
   minigame = {
      type = 'ps-circle', -- Minigame type
      data = {
        circles = 4,
        time = 8
      }
<strong>   },
</strong><strong>   
</strong></code></pre>

#### Minigame Integration

```lua
minigame = {
    type = 'ps-circle', -- Minigame type
    data = {
        circles = 4,
        time = 8
    }
}
```



#### Job Restrictions

```lua
checks = {
    job = {'police', 'ambulance', 'mechanic'}
}
```

or&#x20;

```lua
checks = {
   job = 'police'
}
```

#### Gang Restrictions

```lua
checks = {
   gang = 'ballas'
}
```

or

```lua
checks = {
    gang = {'ballas', 'vagos', 'families'}
}
```

#### Item Requirements

```lua
checks = {
    items = {'crafting_license', 'workshop_key'}
}
```

or

```lua
checks = {
    items = 'crafting_license'
}
```

#### Citizen ID Restrictions

```lua
checks = {
    citizenid = 'ABC12345'
}
```

#### or

```lua
checks = {
    citizenid = {'ABC12345', 'DEF67890'}
}
```

#### Multiple Restrictions

```lua
checks = {
    job = {'mechanic'},
    items = {'advanced_tools'},
    gang = {'mechanics_union'}
}
```

### Usage Examples

#### Basic Workshop

```lua
local workshopCrafting = {
    loc = {
        {
            loc = vector3(123.45, 456.78, 30.12),
            checks = {}
        }
    },
    recipes = {
        lockpick = {
            amount = 1,
            time = 5000,
            anim = 'uncuff',
            recipe = {
                steel = 2,
                plastic = 1
            }
        },
        screwdriver = {
            amount = 1,
            time = 3000,
            anim = 'mechanic',
            recipe = {
                steel = 1,
                rubber = 1
            }
        }
    },
    targetData = {
        label = 'Use Workshop',
        icon = 'fa-solid fa-tools'
    }
}

exports['ps-lib']:registerCrafter(workshopCrafting)
```
