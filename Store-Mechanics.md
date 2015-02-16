Everytime an item is bought, look through ALL items and calculate their costs based on inventory.
When they buy, 
# Buying Items
## Bought Child Item
(Decrease ADC gold by price of item, add to inventory)

All parent items using these child items are now decreased in the amount of the child item.

1. Iterate through all parent items
2. Iterate through all parent child items
3. If parentchild item == ITEM && parentchild item Isn't Accounted for, deduct parent item price by child price, break out of #2

## Bought Parent Item
(Decrease ADC gold by price of item, add to inventory)

When a parent item is purchased, it will consume the current child items in it's build tree. All child items consumed will then return their value to the other parent items they build into.

1. Iterate through ITEM child items
2. Iterate through all children in inventory
3. If child inventory item == ITEM's child, remove that child from inventory, call `RemovedChildFromInventory(child item)`, break out of #2

`RemovedChildFromInventory(PassedInItem)`

--Update cost of main items that use this item

1. Iterate through all parent items
2. Iterate through parent's child items
3. If child item == PassedInItem, update cost of parent item by this PassedInItem, break out of #2



