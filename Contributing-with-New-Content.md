Here are some guides on how to add extra types of content to the prototype.

## Table of Contents
- [New Items](#new-items)
- [New Tracks](#new-tracks)

# New Items

First, add a new ItemData resource to ``scenes/powerups/item_data`` containing the item name and display texture. You can add the textures to ``images/ui``.

![image](https://github.com/fishfolk/drifty/assets/74799857/8264313e-57ee-4035-8b64-4fa645c80633)

Then, create a script extending Item(item.gd) at ``scripts/items``. This script handles how the item reacts in your inventory, and what happens if you press the Use Item button. Item inherits from Object so ``queue_free()`` will delete the item from memory, preferably after it was used or all its charges have been expended. Then, link this script to the "Item Script" section of your ItemData from the last step.

![image](https://github.com/fishfolk/drifty/assets/74799857/6a94d083-4db1-4baa-a01f-090161b3bed3)

Additionally, if your item creates a prop that exists in 3D world you can make a Scene extending PowerUp(power_up.gd) at ``scenes/powerups``, as it implements simple physics and contact detection with vehicles.

Sea Mine powerup scene

![image](https://github.com/fishfolk/drifty/assets/74799857/237a739e-98fd-47ef-9806-56dd5629021c)

Sea Mine powerup script

![image](https://github.com/fishfolk/drifty/assets/74799857/f6534db5-72ac-4098-b53b-63eaad8badcd)

Finally, for the item to show in-game it needs to be added to the item roll tables. The default table used in item boxes is ``same_weight_all_items.tres`` found in ``scenes/powerups/tables``. You can add the ItemData to the table via the Godot editor. You can also add it to new tables.

![image](https://github.com/fishfolk/drifty/assets/74799857/bd5581a9-636a-4888-8aa5-0f83c6f16830)

