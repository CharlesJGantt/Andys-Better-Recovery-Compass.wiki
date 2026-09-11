# Dropped-item despawn protection

This optional world feature applies to **all loaded dropped item entities**, including death drops, manual drops, mob/farm drops, and items from every player in the Overworld, Nether, and End. It does not cover XP orbs.

The default is normal vanilla behavior.

## Understand the two labels

| Control | Protection enabled | Normal despawning |
|---|---|---|
| BP gear: **Pause dropped item deletion** | ON | OFF |
| Operator status: **Dropped item deletion** | OFF | ON |
| Command | `/andys_recovery:deletion false` | `/andys_recovery:deletion true` |

The operator menu saves a world override. That override wins over BP gear changes until **Use pack setting** clears it.

## What protection does

Bedrock's stable Script API does not expose a writable age for a dropped item entity. Every 1,200 game ticks—about 60 seconds while the server is maintaining 20 ticks per second—the add-on replaces an eligible loaded entity with a clone of its complete ItemStack at the same location. The replacement starts a fresh vanilla lifespan.

The refresh copies exposed velocity, rotation, tags, dynamic properties, custom entity name, remaining fire duration, and health where available. It prepares the replacement, copies state, then removes the original without an asynchronous pause. If preparation or removal throws, it attempts to remove the replacement and leaves the original available rather than intentionally keeping two stacks.

Newly observed drops wait one refresh interval. Items already loaded when protection starts or returns from an unloaded state are eligible immediately. A world scan runs every 100 game ticks—about five seconds—and yields between item entities to reduce a single large processing spike.

## What protection cannot do

Protection only prevents normal timeout while script can refresh the entity. It cannot guarantee survival from:

- fire, lava, cactus, explosions, the void, or commands;
- item collection by players, mobs, hoppers, or another add-on;
- another add-on removing or replacing the entity;
- an already-expired or already-destroyed item;
- a nearly expired item that disappears before the first activation scan;
- a loaded item during severe server overload or script failure.

Vanilla item ageing normally pauses with an unloaded chunk, and the script cannot query an unloaded entity. The add-on handles it again when it becomes accessible.

## State that necessarily changes

Refresh creates a new entity. The ItemStack contents are cloned, but the native entity ID, hidden native age, and hidden pickup owner/delay cannot be copied through the stable API. Pickup delay begins again. Other add-ons that remember an entity ID or react to item-spawn events may see a replacement.

Turning **Dropped item deletion ON** stops future refreshes. It does not erase kept items immediately and cannot restore the exact lifespan they had before protection; each item continues ageing from its most recent replacement.

## Performance and responsible use

Kept drops can accumulate indefinitely while their chunks are loaded. Large farms, public servers, and ticking areas can build thousands of entities, increasing memory, networking, render, and tick cost. Protection is intended as a recoverability option, not permanent storage or an item backup.

Operators should:

1. test the setting in a copy of the world;
2. monitor farm and public-drop areas;
3. periodically collect or intentionally remove unwanted items;
4. return deletion to ON if entity counts affect performance;
5. test every grave, inventory, hopper, sorting, or entity-tracking add-on used alongside it.

If a refresh error occurs, operators receive a message directing them to the Minecraft Content Log. The add-on rate-limits these warnings to avoid chat spam.
