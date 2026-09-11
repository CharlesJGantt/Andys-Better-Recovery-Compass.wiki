# Compatibility and troubleshooting

## Compatibility

Minecraft Bedrock 26.30+; both linked packs are required. No external companion add-on is required. Code targets stable server 2.8.0 and server-ui 2.1.0 APIs, with no beta dependency, experiment, or cheat requirement. Both manifests declare `metadata.product_type: addon`, and every custom command declares `cheatsRequired: false`.

The Resource Pack declares `capabilities: ["pbr"]`. Its custom beam and item-pulse textures have texture-set declarations with color and emissive MER layers, allowing Standard graphics to use the color textures and Vibrant Visuals to use their PBR material data. Records are per player and scoped to the current world. All three vanilla dimensions are handled. Realms and dedicated servers are intended targets, with native engine testing still pending.

Grave/keep-inventory packs can prevent normal source-player drop events. Such items are not guessed to belong to the player. The optional despawn refresh changes entity IDs and native pickup delay, so compatibility with other entity-tracking packs must be checked. The pack is configured to preserve achievement eligibility; another active pack or an ineligible world setting can still affect the world.

### Compatibility matrix

| Area | Intended behavior | Important limit |
|---|---|---|
| Single-player | Full death history, HUD, menus, marker, scanner, and optional global protection. | Native Minecraft testing is still pending for this build. |
| Multiplayer | Each player owns separate records, preferences, target, scanner, and private particles. Global item deletion is shared. | Other players can move or collect items; only matched player pickup events are accounted. |
| Overworld / Nether / End | Death recording, history, item tracking, and protection cover all three. | Only Overworld↔Nether receives 8:1 coordinate guidance. |
| Realms | Intended with both packs distributed to clients. | Import, permissions, persistence, and particle rendering still need Realm testing. |
| Dedicated server | Console can inspect settings and control deletion plus all ten recovery systems. | Verify pack installation, client RP delivery, API modules, permissions, persistence, and tick load. |
| Standard / Vibrant Visuals | Custom particles provide color textures and PBR emissive texture sets. | Appearance, fog, opacity, occlusion, and long-range visibility require testing in both modes. |
| `keepInventory` gamerule | Coordinates/history still record. | No ordinary death drops may exist to identify or auto-complete. |
| Grave/corpse/inventory packs | Coordinates can still record when the player death event remains available. | Scripted item movement may prevent authoritative attribution; refresh can conflict with entity-ID tracking. |
| Hoppers/mobs/water | Items can still move and be collected normally. | Non-player collection does not create matched owner pickup credit; moved items can leave the scan range. |
| Custom items | Snapshot/drop text and cloned ItemStack data are intended to work generically. | Icons may be absent; another pack's undocumented entity behavior is not guaranteed. |

## Troubleshooting

### The needle points somewhere different
Selecting history changes the enhanced HUD/marker; the vanilla needle always points to the latest death. Follow the displayed direction for an older target.

### No marker or highlighted items
Enable both packs, hold the compass, select a target and check personal preferences. The target must be in the same dimension and loaded. Rendering distance and solid terrain affect particle visibility. Pulses cover your attributed death drops plus any other loose item lying at the death site, so a grave or keep-inventory pack that drops items itself does not hide them; items already claimed by another death or another player are excluded.

### No nearby scan, or recovery never clears
Move within 32 blocks of the selected death and enable the scanner. Merging, destruction, unloading and ambiguous pickup events can leave recovery unconfirmed. Review the unaccounted list and explicitly mark complete once satisfied.

### Gear changes seem ignored
A saved world override wins over the gear. In the operator stick menu select **Use pack setting**. Personal recovery choices reset separately with **Use pack defaults**. If the retail gear API does not expose a value, use the in-game menu.

### Items still disappear
Protection pauses despawn through periodic refresh; it does not protect against fire, lava, cactus, explosions, the void or other packs. Activation may be too late for an almost-expired item. Deletion ON resumes normal ageing without immediately erasing drops.

### A menu does not open
Close chat or another open form. Stand, then crouch while holding the compass or named stick. The stick requires operator permission. Use `/andys_recovery:menu` as an alternative.

### Nothing happens after I die

Confirm both packs are active at version 0.3.7 and inspect the Minecraft Content Log for missing Script API modules or script errors. Run `/andys_recovery:status` as an operator, or `andys_recovery:status` at the server console, and confirm `deathRecording=on`. Deaths that happened before installation are not imported. The add-on does not automatically give or craft the compass.

### The History button is empty

History begins with the first player death observed while this version lineage is active. A compatible 0.1.0 latest-death record migrates once, but Minecraft's private vanilla death history is unavailable to scripts. Use the manual estimate only when no exact add-on record exists.

### My important older death is not selected

Open **Death history**, locate the desired entry, open it, and choose **Track this death**. Empty-death protection only preserves an already active unresolved record that contains inventory/drop information, and it can be disabled in personal preferences. A later death proven to have actual drops can become active.

### I have to choose Track this death after every death

You should not: a fresh death becomes the tracked target on its own, even when its inventory snapshot is empty or unavailable. The one exception is **Protect target after empty death** being ON while an earlier unresolved target still holds gear — then the later empty death is saved but not tracked, and chat names the death that is still being followed. That preference is OFF by default; a world that had its Recovery preferences opened before 0.3.7 could still carry the old ON value, which 0.3.7 migrates away automatically on the next read.

### The HUD appears with the compass put away

Set **HUD: held** in Recovery preferences. **HUD: inventory** intentionally shows a basic line whenever a Recovery Compass is in one of the main 36 inventory slots. Choose **Use pack defaults** if a saved personal override is masking the gear default.

### The HUD is off but I still see particles

HUD controls action-bar text. Marker, item highlights, and scanner are separate settings activated by holding the compass. Set **Death marker range: Off** and **Item highlights: off** to disable particles.

### The beam is shorter, clipped, or invisible near a ceiling

Version 0.3.7 emits ten overlapping solid 16-block segments, 0.75 blocks wide, starting at the recorded death Y and reaching up to 160 blocks. The top is clipped when it meets the dimension ceiling. Confirm `marker=on`, the personal marker range is not Off, the target is in the same loaded dimension, and client particles/render distance allow it.

### The beacon stopped showing even though marker is on

Returning to within 3 blocks of the beacon after travelling away silences it for that death, and the silence persists even after stepping away again — this is intentional, so it does not keep glowing after the drops are already reclaimed. Dying at the site, or respawning next to it, never counts — the silence needs a real departure and return. Chat tells you the first time this happens. Use **Relight death beacon** in Recovery preferences, or reopen the death in history and choose **Track this death**, to bring it back.

### The nearby count differs from my inventory stack count

The HUD counts currently loaded attributed item entities, not original inventory slots or total item units. Vanilla merging can reduce entity count, splitting/movement can change it, and snapshot-only items may never have dropped. Open **Nearby tracked drops** for the current list and **Items not yet accounted for** for recovery evidence.

### An item I collected remains unaccounted

Owner credit requires an unambiguous before/after player pickup match. Same-kind merges, mixed sources, a larger merged amount, hoppers, mobs, or another add-on changing the item can prevent credit. This conservative false negative is intentional. Verify your inventory and use **Mark recovery complete** when satisfied.

### The target cleared when I only reached the coordinates

Turn **Dismiss on arrival (8 blocks)** OFF. When enabled, arrival records the death as dismissed without claiming recovery. Select the record from history again if needed.

### The target never auto-clears

Confirm **Auto-clear confirmed recovery** is ON. Automatic completion also requires at least one attributed death stack, a closed capture window, no known attribution failure, all quantities credited to the owner, and no snapshot-only remainder. Use manual completion for keep-inventory, vanished items, ambiguous merges, other-player collection, or scripted grave handling.

### The despawn controls appear backwards

They describe opposite concepts. BP gear **Pause dropped item deletion ON** enables protection. Operator-menu **Dropped item deletion OFF** also enables protection. The command follows deletion: `false` protects, `true` resumes vanilla ageing.

### The pack gear changed but gameplay did not

A saved operator deletion override wins until **Use pack setting** clears it. Separately, saved personal recovery preferences win until **Use pack defaults** clears them. The retail pack-settings API path is still awaiting in-game verification, so use the persistent menus if the gear is not exposed correctly.

### Protection is causing lag or too many items

Set **Dropped item deletion ON** in the operator menu or run `/andys_recovery:deletion true`. Collect or intentionally remove unwanted items, especially around farms and ticking areas. Resuming deletion does not instantly purge the entities; normal ageing continues from each item's latest refresh.

### The server says an item could not be protected

Check the Content Log for the underlying error and note the affected item/add-ons. The replacement process attempts rollback, but engine and third-party interactions need playtesting. Temporarily turn protection off if errors repeat.

### My survey estimate is rejected

Take every reading in the same dimension, move at least 50 blocks from every earlier position, and move sideways rather than directly toward the target. Align the needle straight ahead and let it settle. A third reading must agree within the tool's 16-block line-fit threshold. Rejected attempts keep earlier readings.

### My survey estimate is inaccurate

It is an approximate horizontal intersection based on manual alignment and the vanilla compass sprite. It cannot read the needle, recover Y, or prove an error radius. Use it as a search area. Exact records begin only after a death observed by the add-on.

## Reporting problems

Report to AndyTheMakerMC through the distribution page's comments/issues once published, or through [the creator website](https://andythemakermc.xyz). Include add-on and Bedrock versions, device, enabled packs, dimension, relevant settings, exact reproduction steps and Content Log errors. Mention whether death involved a grave/keep-inventory pack or item merging.
