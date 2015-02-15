# Buying Items
## Bought Child Item
(Decrease ADC gold by price of item, add to inventory)

All parent items using these child items are now decreased in the amount of the child item.

1. Iterate through all parent items
2. Iterate through all parent child items
3. If parentchild item == bought child item, deduct parent item price by child price, break out of #2

## Bought Parent Item
(Decrease ADC gold by price of item, add to inventory)

When a parent item is purchased, it will consume the current child items in it's build tree. All child items consumed will then return their value to the other parent items they build into.

1. Iterate through bought parent's child items
2. Iterate through all child inventory
3. If ADC child item == bought parent's ith child item, remove that child ADC item from inventory, call `RemovedChildFromInventory(child item)`, break out of #2

`RemovedChildFromInventory`

--Update cost of main items that use this item

1. Iterate through all parent items
2. Iterate through parent's child items
3. If child item == PassedInItem, update cost of parent item by this child item, break out of #2



