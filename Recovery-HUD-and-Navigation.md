# Recovery HUD and navigation

The enhanced HUD follows the death selected in **Death history**. Hold a vanilla Recovery Compass to activate the full recovery display. The add-on does not replace the item, change its recipe, or create a separate compass.

## Reading the full HUD

![The held-compass HUD in the field.](screenshots/recovery-hud.png)

*The held-compass HUD in the field.*


A same-dimension display can resemble:

```text
Death #7 ↖ 318m NW | ↓ 46 blocks | 3D 321m
X -1487 Y -23 Z 3841 | 3m 42s ago | 11 tracked stacks nearby | Drops active
```

Each field has a specific meaning:

| Field | Meaning |
|---|---|
| `Death #7` | The history entry currently selected as the enhanced recovery target. |
| `↖` | Direction to turn relative to where you are currently facing. `↑` means ahead, `←` means left, and so on. |
| `318m NW` | Horizontal distance and world-cardinal direction. One displayed metre corresponds to one block. |
| `↓ 46 blocks` | The death is lower than your current position. `↑` means higher. **same level** appears within one block. |
| `3D 321m` | Straight-line distance including vertical separation. Use this with the horizontal and vertical values to plan cave routes. |
| `X / Y / Z` | Floored block coordinates recorded at death. The underlying event position retains its fractional coordinates. |
| `3m 42s ago` | Real elapsed time since the death record was created. This is not an item-despawn countdown. |
| `11 tracked stacks nearby` | Eleven currently loaded item entities attributed to this death were found by the latest nearby scan. It is a stack/entity count, not an item-unit total. |
| `recovery unconfirmed` | No attributed stack is visible in the loaded scan. This does not prove the items were collected or destroyed. |
| `Drops active` | At least one tracked drop is loaded while normal despawn ageing is enabled. |
| `Despawn paused` | The world-wide item deletion setting is OFF, so the add-on is refreshing loaded dropped items. |

The direction arrow is relative to your view. The cardinal letters describe the world direction from you to the target. They answer different questions: the arrow tells you how to turn; the letters help orient against maps and coordinates.

## Basic inventory HUD

By default, putting away the compass clears the recovery action bar and stops the marker, highlights, and scanner. Set **HUD: inventory** if you want a smaller coordinate line whenever a Recovery Compass is anywhere in the main 36-slot inventory. Inventory mode shows the selected death number, coordinates, and dimension. It does not activate the world marker, item pulses, or nearby scanner until the compass is held.

Set **HUD: off** to suppress both held and inventory action-bar text. Holding the compass can still activate marker, highlight, scanner, arrival, and completion behavior according to their individual settings.

## Another dimension

If the selected death is in another dimension, the HUD shows its dimension and exact recorded coordinates and asks you to enter that dimension. Between the Overworld and Nether, it also gives a mathematical portal-coordinate equivalent:

- From the Nether toward an Overworld death: divide the target X and Z by 8.
- From the Overworld toward a Nether death: multiply the target X and Z by 8.
- Negative results are floored to block coordinates.

These values help choose a portal area. They do not predict Minecraft's final portal placement, safe platform, terrain, linking search, or existing-portal selection. The End has no 8:1 conversion.

## The echo beacon

![The private echo beacon marking a death site.](screenshots/beacon-night-1.png)

*The private echo beacon marking a death site.*

![Anchored at the recorded death Y, rising up to 160 blocks.](screenshots/beacon-day-2.png)

*Anchored at the recorded death Y, rising up to 160 blocks.*


While the compass is held, in the same dimension, and within the selected marker range, the add-on emits a private emissive cyan beam at the death coordinates. Ten overlapping 16-block segments form a column up to **160 blocks tall and 0.75 blocks wide**. It updates once per second and is visible only to that recovering player through the per-player particle API.

The first segment is centered eight blocks above the recorded death Y, placing its lower edge at the death site. Segments continue upward until reaching the dimension ceiling; a death less than 160 blocks below the ceiling therefore has a clipped top. Marker choices are **Off, 64, 128, 256, or 512 blocks**. A long setting does not load chunks or bypass client render distance, fog, terrain, or particle settings.

The marker is a particle billboard, not a beacon block, light source, locator-bar waypoint, or through-wall outline. It does not alter terrain and vanishes shortly after the compass is put away.

Returning to within **3 blocks** of the beacon, after having travelled away from it, silences it for that death, so it does not keep glowing once you have reached the site and reclaimed the drops. Chat confirms this the first time it happens for a death. The silence persists even after you back away again. **Relight death beacon** in Recovery preferences clears it, and so does reopening the death in history and choosing **Track this death**.

## Arrival and completion cues

At eight blocks or closer, **Echo cues** plays one quiet arrival sound for that approach. Moving around inside the arrival radius does not repeatedly replay it for the same active target. Selecting the target again resets its arrival state.

If **Dismiss on arrival** is ON, entering the eight-block radius dismisses the target immediately. Dismissal only means you reached the site; it does not claim the items were recovered.

When conservative pickup accounting confirms recovery and **Auto-clear confirmed recovery** is ON, the active target is marked recovered, cleared from the HUD, retained in history, and a completion sound plays when Echo cues are enabled.

## Common navigation questions

### The vanilla needle and arrow disagree

The vanilla needle always targets Minecraft's latest death. The add-on's HUD, beam, and scanner can target any saved death. For an older selected death, follow the enhanced arrow and coordinates.

### The arrow changes while I turn

That is expected. It is relative to your current facing direction. The cardinal direction remains tied to the world.

### The 3D distance increases while the horizontal distance falls

You are approaching horizontally while moving farther above or below the death. Follow the vertical indicator or locate a cave route.

### I selected a death but see no beam

Hold the compass, enter the target dimension, move inside the configured marker range, and make sure **Death marker range** is not Off. The target chunk and particle must also be renderable by the client.
