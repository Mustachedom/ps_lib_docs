# registerCallback

**Description**

This is how you register a callback

**Parameters**

* `name` (string) - The name of the callback
* `cb` (function) - the function to run&#x20;

**Example Use Case**

```lua
-- for client sided callbacks
ps.registerCallback('test', function()
   return 'Test Working'
end

-- for server sided callbacks
ps.registerCallback('test', function(source)
   return 'Test Working'
end
```

