# removeItem

**Description**

Removes a specified number of an item from a player's inventory.

**Parameters**

* `identifier` (string): The citizen ID of the player.
* `item` (string): The name/key of the item to remove.
* `amount` (number, optional): Number of items to remove (default: `1`).
* `slot` (number, optional): Slot to remove from. If false, removes from all slots (default: `false`).
* `reason` (string, optional): Reason for removal (default: `'ps_lib Remove Item'`).

**Return Value**

* Returns the result of your inventories export or removal process
* Triggers ItemBox event if required by inventory

**Example Use Case**

<pre class="language-lua"><code class="lang-lua"><strong>if ps.removeItem("1234567890", "bread", 2) then
</strong>    print("Removed 2 breads from player.")
end
</code></pre>
