# Dependancies

Luckily we have no major dependancies BUT that doesnt mean load order isnt important.\
\
What we recommend is starting ps\_lib **AFTER** these scripts\


```
1. Your Framework, i.e. qb-core, es_extended, qbx_core
2. Your Inventory, i.e. qb-inventory, ps-inventory, ox_inventory etc..
3. Your target system i.e. qb/ox target, devyn-interact
4. your emote menu, i.e. rp,dp, scully emotes

```

Why? well this is too ensure we load the proper files in ps\_lib on start. There should be a failsafe if this starts after (besides your framework) but for the smoothest experience just start this after :)\
\
It also needs to be started **BEFORE** any script that uses ps\_lib\
\
Example:&#x20;

```
ensure qb-core
ensure qb-target
ensure qb-inventory
ensure rpemotes
ensure ps_lib
ensure ps-dispatch
```

