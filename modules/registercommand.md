# registerCommand

This is for **SERVER SIDED** Only.&#x20;



Parameters

<table><thead><tr><th>Paramaters</th><th>Type</th><th data-hidden></th></tr></thead><tbody><tr><td>name</td><td>string</td><td></td></tr><tr><td>data</td><td>table</td><td></td></tr><tr><td>function</td><td>function</td><td></td></tr></tbody></table>

This Table below represents the "data" parameter parameters.\


<table><thead><tr><th width="111">param</th><th width="107">required</th><th width="131">type</th><th width="524">example</th></tr></thead><tbody><tr><td>help</td><td>no</td><td>string</td><td>'This Is A Test Command'</td></tr><tr><td>description</td><td>no</td><td>table</td><td><p></p><pre class="language-lua"><code class="lang-lua">description = {
        {
            name = 'script',
            help = 'Script Name'
        },
        {
            name = 'type',
            help = 'Type of print to turn on'
        }
    }
</code></pre></td></tr><tr><td>admin</td><td>no</td><td>boolean</td><td><pre class="language-lua"><code class="lang-lua">admin = true
</code></pre></td></tr><tr><td>job</td><td>no</td><td>string or table</td><td><pre class="language-lua"><code class="lang-lua">job = 'police'
or
job = {'police', 'mechanic'}
</code></pre></td></tr><tr><td>gang</td><td>no</td><td>string or table</td><td><pre class="language-lua"><code class="lang-lua">gang = 'ballas'
or
gang = {'ballas', 'vagos'}
</code></pre></td></tr><tr><td>jobRank</td><td>no </td><td>number</td><td><pre><code>jobRank= 1
-- not required but will allow job members
-- with this rank and ABOVE to do the command

</code></pre></td></tr><tr><td>gangRank</td><td>no</td><td>number</td><td><pre><code>gangRank = 1
-- not required but will allow gang members
-- with this rank and ABOVE to do the command

</code></pre></td></tr><tr><td>jobType</td><td>no</td><td>string or table</td><td><pre><code>jobType = 'leo'
or
jobType = {'leo', 'ems'}
</code></pre></td></tr><tr><td>citizenid</td><td>no</td><td>string or table</td><td><pre><code>citizenid = 'leo'
or
citizenid = {'123', '456'}
</code></pre></td></tr></tbody></table>

\
**\*\*IN USE\*\***

```lua
ps.registerCommand('ps-print',{
    admin = true,
    help = 'Turn On Types Of Prints',
    description = { -- gives chat message for args required
        {
            name = 'script',
            help = 'Script Name'
        },
        {
            name = 'type',
            help = 'Type of print to turn on'
        }
    }
}, function(source, args, rawCommand)
    local resource = args[1]
    local type = args[2]
    TriggerClientEvent('ps_lib:client:print', source, key, resource, type)
    TriggerEvent('ps_lib:print', resource, type)
end)
```
