# Features and configuration

This page is the compact reference. For full explanations, use [Recovery HUD and navigation](Recovery-HUD-and-Navigation), [Menus and settings](Menus-and-Settings), [Death history and item tracking](Death-History-and-Item-Tracking), [Dropped-item despawn protection](Dropped-Item-Despawn-Protection), and [Earlier-death estimation](Earlier-Death-Estimation).

## Controls and activation

1. Import **Andys_Better_Recovery_Compass_0.3.7.mcaddon** into Minecraft Bedrock **26.30 or newer** (manifest engine 1.26.30). Enable both linked packs on the world.
2. Open the Behavior Pack gear to choose world defaults. **Pause dropped item deletion** defaults OFF, so normal despawning remains active.
3. Die while the add-on is running. After respawn, chat gives your recorded XYZ and dimension.
4. Hold a vanilla Recovery Compass for direction, horizontal and 3D distance, height difference, elapsed time and nearby tracked-stack count.
5. Stand, then crouch with the compass to open **Death history**, **Active recovery**, and **Recovery preferences**.
6. Operators can rename a vanilla stick **RecoverySettings**, hold it, then crouch or interact with a block to open world settings.

The compass and stick remain vanilla items. You obtain and craft them normally. Both packs declare the add-on product type, stable Script APIs are used, the Resource Pack declares Vibrant Visuals PBR support, and no experimental toggle or cheat is required. Native achievement behavior remains on the playtest checklist. If gear values do not apply, use the persistent operator menu.

Players can also enter `/andys_recovery:menu`. Operators use `/andys_recovery:deletion false|true`, `/andys_recovery:feature <feature> false|true`, and `/andys_recovery:status`. Dedicated-server console uses the same administrative commands without the leading slash. Command blocks cannot use them.

## Settings

| Setting | Default | Choices / behavior |
|---|---|---|
| Pause dropped item deletion (pack gear) | OFF | ON enables protection for all loaded dropped items in all three vanilla dimensions. |
| Dropped item deletion (operator menu) | Follow pack gear | OFF protects; ON resumes normal ageing. Saved world override wins until **Use pack setting**. |
| World recovery features (operator menu) | All ON | Independent global switches for recording, chat, HUD, marker, highlights, scanner, sounds, auto-clear, target protection, and estimation. |
| HUD | Held compass | Held / compass in inventory / off. Inventory mode shows basic coordinates. |
| Death marker range | 256 blocks | Off / 64 / 128 / 256 / 512, subject to loaded chunks and rendering distance. |
| Item highlights | Priority | Priority / all tracked death drops / off. |
| Nearby scanner | ON | Begins within 32 blocks of the active death; scans tagged drops within 48 blocks of that site. |
| Echo cues | ON | Arrival and completion sounds. |
| Auto-clear confirmed recovery | ON | Requires confirmed owner pickup receipts; missing entities alone never count as collected. |
| Dismiss on arrival | OFF | Optionally dismiss at 8 blocks; dismissal is not proof of item recovery. |
| Protect target after empty death | OFF | ON keeps the earlier unresolved target when the later death has an empty or unavailable inventory snapshot, instead of tracking the new death. |
| History limit | 10 | 5 / 10 / 20 / 50; pruning retains the selected target. |

Personal preferences override recovery defaults from the pack gear. The gear provides opt-in basic inventory HUD and disable toggles for the marker, highlights, scanner, sounds, auto-clear and empty-death protection. **Use pack defaults** resets personal recovery choices. The global item-deletion override is separate and remains operator-controlled. Lowering history capacity asks before pruning.

## Recovery details and history

Death records include exact event XYZ, dimension, biome, game day, cause, and an observed inventory/armor/offhand/XP snapshot. Living-player snapshots run every five game ticks; the menu reports how recently the snapshot was observed, or marks it unavailable. It is an informational record, not an inventory backup. Item details include names, quantities, durability, enchantments and abbreviated lore; nested container contents are not expanded.

Select any retained death to change the enhanced HUD, marker and scanner target. **The vanilla compass needle still points to your latest death.** A fresh death always becomes the tracked target by default, even if it's empty; turn on **Protect target after empty death** to keep your earlier recovery target through an empty chain death instead. Confirmed new drops can correct an initially empty/unavailable snapshot.

The compass activates a private emissive cyan death-site marker up to 160 blocks tall and 0.75 blocks wide, anchored to the recorded death Y, and highlights the items at your death site. Critical gear gets a stronger pulse in Priority mode; everything else pulses normally. Known vanilla item icons accompany the paginated item lists; unrecognized/custom items use text.

Returning to within 3 blocks of the beacon after travelling away silences it for that death; **Relight death beacon** in Recovery preferences or re-tracking the death from history brings it back.

The scanner counts loaded tagged stacks, whose counts may change through merging or movement. **Items not yet accounted for** separates owner pickup evidence from uncertainty and reports pickups by others. It never promises that missing items remain on the ground. You can explicitly mark recovery complete or dismiss a target; either remains in history until pruned. Automatic completion is conservative and may require manual confirmation after ambiguous merges or interference by another add-on.

In another dimension, the HUD identifies the destination. Overworld/Nether travel includes the approximate 8:1 portal coordinate equivalent; actual portal placement and linking may differ. The End has no portal-coordinate conversion.

Putting the compass away stops marker/highlight emissions and the default HUD. Existing short particles fade within about one second. The optional inventory HUD can keep basic coordinates visible.
