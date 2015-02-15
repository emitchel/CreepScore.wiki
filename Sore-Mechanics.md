# Buying Items
## Bought Child Item
(Decrease ADC gold by price of item, add to inventory)

1. Iterate through all parent items
2. Iterate through all parent child items
3. If parentchild item == boughtchild item, deduct parent item price by child price, break out of #2

## Bought Parent Item
(Decrease ADC gold by price of item, add to inventory)

1. Iterate through bought parent's child items
2. Iterate through all child inventory
3. If ADC child item == bought parent's ith child item, remove that child ADC item from inventory, call `RemovedChildFromInventory(child item)`, break out of #2

`RemovedChildFromInventory`

--Update cost of main items that use this item

1. Iterate through all parent items
2. Iterate through parent's child items
3. If child item == PassedInItem, update cost of parent item by this child item, break out of #2



