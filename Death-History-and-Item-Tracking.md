# Death history and item tracking

## What a death record contains

![The observed inventory snapshot, paginated eight entries at a time.](screenshots/death-inventory-menu-1.png)

*The observed inventory snapshot, paginated eight entries at a time.*

![Known vanilla items show their own icon.](screenshots/death-inventory-menu-2.png)

*Known vanilla items show their own icon.*


For each player death observed while the add-on is running, the add-on saves:

- exact event position and dimension;
- biome, game day, damage cause, and damaging entity name/type when available;
- an observed inventory snapshot from the last living sample, including 36 main inventory slots, helmet, chest, legs, feet, and offhand;
- XP level and total XP observed in that sample;
- item type, amount, custom name, damage/durability, up to twelve enchantments, and up to two abbreviated lore lines;
- confirmed item entities reported as dropped by that dead player;
- conservative pickup receipts for the owner and a separate count for other players;
- elapsed wall-clock time and record state.

Living snapshots are sampled every five game ticks. A death uses a sample only when it is at most ten ticks old. The death record identifies unavailable or partial snapshots instead of inventing missing information. A snapshot describes what was observed shortly before death; curse-of-vanishing items, broken equipment, scripted inventory changes, nested container contents, and last-moment changes can differ from the actual drops.

The add-on never stores items for restoration. A saved description is not an item backup.

## History and active targets

Each player owns an independent history. The default capacity is ten deaths and can be set to 5, 10, 20, or 50. Death numbers increase chronologically; the list displays newest first. Records survive reconnects and world restarts.

Only one enhanced target is active for a player at a time. Selecting an older entry changes that player's action-bar guidance, beam, scanner, highlights, and arrival behavior. It cannot change the hidden target used by the vanilla Recovery Compass needle.

When **Protect target after empty death** is ON, an unresolved recovery with recorded inventory/drop information stays active if the next death has a complete empty snapshot or no usable snapshot. The new death is still saved in history. If confirmed new drops arrive for that new death during its short capture window, it can replace the protected target unless the player already chose another target.

This protects the usual chain-death case: Death #1 contains your equipment; Death #2 happens while running back with nothing. The add-on retains #1 even though vanilla changes its needle to #2.

## How drops are attributed

The add-on does not claim every item near a death. It accepts item entities supplied by the stable source-player item-drop event when:

- the source is the dead player;
- the event occurs within ten game ticks of the death, including supported drop-before-death ordering;
- the item is in the same dimension and within six blocks of the recorded death;
- the item can be inspected as a valid item entity;
- it is not already assigned to another death.

Accepted items receive a player ID, death ID, stack fingerprint, original amount, and death tag. This data survives the add-on's own despawn refresh. Living manual drops, mob drops, earlier litter, and another player's items are excluded.

Attribution is capped at 128 item entities for a death and records an incomplete-attribution warning if an authoritative item cannot be inspected or falls outside the supported capture. That warning disables automatic completion so uncertainty is not hidden.

## Nearby scanning and highlighting

![Death drops highlighted at the site, visible in a dark cave.](screenshots/item-glow-cave-1.png)

*Death drops highlighted at the site, visible in a dark cave.*

![Arriving at the site: beacon overhead, drops highlighted below.](screenshots/item-glow-beacon-2.png)

*Arriving at the site: beacon overhead, drops highlighted below.*


Hold the compass in the death dimension and move within 32 blocks of the selected death. The engine queries tagged items within 48 blocks of the death site, which permits attributed items to have moved somewhat in water or after merging. The HUD reports loaded item entities as **tracked stacks nearby**.

Highlights are private particles above attributed item entities within 32 blocks of the player. They do not reveal unrelated items. The per-viewer budget is 24 pulses per second; the selection rotates through large piles.

In **Priority** mode:

- Critical: netherite items, diamond tools/armor, elytra, shulker boxes, totems, enchanted books, Recovery Compasses.
- Important: iron tools/armor, diamonds, emeralds, gold ingots, nether stars, ancient debris, maps, potions, echo shards, and otherwise enchanted items.
- Common: everything else. Common stacks use the regular pulse.

**All** mode uses regular pulses for every attributed loaded stack. **Off** disables pulses without deleting attribution or history.

## Pickup accounting

For a pickup to count, the before-pickup item entity and the after-pickup ItemStack must agree on one stack fingerprint and a plausible quantity. Fingerprints include type, custom name, damage, enchantments, and lore. The amount credited never exceeds the attributed remaining amount.

The owner's receipts and other-player receipts are stored separately. A pickup by another player remains **not yet accounted for** from the owner's recovery perspective, while the menu reports the observed other-player item-unit total.

No credit is awarded when same-kind sources are mixed, multiple candidates are ambiguous, a merged stack is larger than the original attributed amount, a hopper/mob handles the item without matching player events, or another add-on changes the stack between events. This can produce false negatives, but avoids claiming recovery without evidence.

## Items not yet accounted for

The list combines observed snapshot groups with confirmed drop groups, subtracting only matched owner pickup receipts. Snapshot-only entries stay visible because they might represent a vanished item, broken equipment, an item retained by another system, or incomplete drop attribution.

The list means exactly **not yet accounted for**. It does not mean every listed item remains on the ground. An item may have:

- burned, exploded, fallen into the void, or been destroyed by another mechanic;
- been moved outside the scan area or into an unloaded chunk;
- merged with another source and become ambiguous;
- been collected by a hopper, mob, another player, command, or add-on;
- never dropped because of vanishing, breakage, keep-inventory behavior, or scripted handling;
- despawned while normal deletion was active.

## Automatic and manual completion

Automatic completion requires all of the following:

1. the ten-tick drop capture window has closed;
2. at least one valid stack was attributed;
3. no known attribution limit or inspection failure occurred;
4. matched owner receipts cover every attributed quantity;
5. no snapshot-only/unaccounted entry remains;
6. **Auto-clear confirmed recovery** is ON.

If any condition cannot be proven, the target remains active. Use **Mark recovery complete** when you have personally verified the result. Use **Dismiss target** when you only want to stop tracking. Both records remain in history and can be selected again.

Retracking a recovered entry suppresses immediate auto-clear, allowing you to revisit its coordinates and record details.
