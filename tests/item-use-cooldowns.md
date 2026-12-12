# Inventory cooldown regression checks

Use an authorized, stationary bot with a reusable, instant, self-use item and another item with a different
spell in the same cooldown category and spell family. Both items should be usable by the bot when ready.

Send each `ITEM_USE` request with a fresh token and the current bag, slot, item ID and stack count.
Allow for the bridge rate limit between requests. Check the status and reason in `INVENTORY_ITEM_USE`.

1. Use the first item while ready. Expect `OK` with reason `OK` and an active cooldown even though the
   item count stays the same and there is no ongoing cast.
2. Retry the same item during its cooldown. Expect `ERR` with reason `NOT_READY` and no additional use.
3. Use the second item while the shared category cooldown is active. Expect `ERR` with reason `NOT_READY`.
4. After the shared cooldown expires, use the second item again. Expect `OK` with reason `OK`.
5. Use a ready consumable that the bot can use on itself. Expect `OK` with reason `OK` and one fewer item.
