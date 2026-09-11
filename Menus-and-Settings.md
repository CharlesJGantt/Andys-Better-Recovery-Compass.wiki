# Menus and settings

This page documents every player-facing button, world control, and server command in version 0.3.7.

## Opening the Recovery Compass menu

Hold a vanilla Recovery Compass while standing, then crouch once. The menu opens on the transition from standing to crouching. If it does not open, stand fully and crouch again after closing chat or another form. `/andys_recovery:menu` opens the same menu for any player and does not require cheats.

## Main menu

![The main menu header and active recovery.](screenshots/main-recovery-menu-1.png)

*The main menu header and active recovery.*

![The rest of the main menu. World settings appears for operators only.](screenshots/main-recovery-menu-2.png)

*The rest of the main menu. World settings appears for operators only.*


The menu header shows the current active target or saved estimate, effective world item-deletion state, survey progress when present, and a reminder that the vanilla needle cannot be reassigned.

| Button | What it does |
|---|---|
| **Active recovery — death #N** | Opens the selected death record and all recovery actions. If no active recorded death exists, the first button instead prints the available coordinates in chat. |
| **Death history** | Opens the paginated list of recorded deaths. Pick any retained entry to inspect or track it. |
| **Recovery preferences** | Opens personal HUD, marker, highlighting, scanner, sound, completion, target-protection, and history settings. |
| **Estimate an earlier death** | Starts the manual Recovery Compass bearing workflow only when no exact add-on-observed latest death exists. |
| **Take next compass reading** | Appears instead when a bearing survey is already in progress. Arms the next reading. |
| **Clear compass survey and estimate** | Deletes the pending readings and the saved X/Z estimate. It never deletes recorded death history. |
| **World settings** | Operator-only shortcut to the same menu opened by the `RecoverySettings` stick. Permission is checked again after the form closes. |

Closing or cancelling a menu changes nothing.

## Death history

![The arrow marks the death the HUD, beacon and scanner are following.](screenshots/death-history-menu.png)

*The arrow marks the death the HUD, beacon and scanner are following.*


History shows eight deaths per page, newest first. Each entry displays its death number, elapsed time, dimension, XYZ, and state:

- `▶` marks the currently selected enhanced target.
- `unresolved` means the record is available and has not been marked recovered or dismissed.
- `recovered` means confirmed or manually completed.
- `dismissed` means removed as the active target without asserting item recovery.

**Previous page** and **Next page** stay within available pages. **Back** returns without changing the target. Selecting an entry opens its death record; it does not immediately track it.

## Death record menu

![Record header: coordinates, biome, cause, XP, snapshot age and distances.](screenshots/death-record-menu-1.png)

*Record header: coordinates, biome, cause, XP, snapshot age and distances.*

![Record actions begin with Track this death.](screenshots/death-record-menu-2.png)

*Record actions begin with Track this death.*

![The remaining record actions.](screenshots/death-record-menu-3.png)

*The remaining record actions.*


The record header includes dimension, coordinates, biome, game day, cause, elapsed time, state, observed XP, number and age of inventory snapshot stacks, confirmed death-drop stack count, attribution warnings, current distances, approximate portal coordinates when applicable, and effective despawn status.

| Button | What it does |
|---|---|
| **Track this death** | Makes this record the enhanced HUD, beam, and scanner target. Recovered or dismissed entries can be tracked again without immediately auto-clearing. The vanilla needle is unchanged. |
| **Observed inventory, armor and offhand** | Opens the pre-death informational snapshot. It includes main inventory slots, equipped armor, and offhand entries captured in the last valid sample. |
| **Nearby tracked drops** | Shows the latest loaded scan for attributed drops. First track this death, hold the compass, enable the scanner, stay in the same dimension, and move within 32 blocks. |
| **Items not yet accounted for** | Compares observed inventory and confirmed drops against conservative owner-pickup receipts. It reports how many item units were observed picked up by other players. |
| **Mark recovery complete** | Opens a confirmation. **I recovered my items** marks the record recovered, clears it as the active target, keeps it in history, and plays the completion cue if enabled. |
| **Dismiss target** | Clears the active target and records a dismissed state without claiming recovery. The record remains selectable. |
| **Back** | Returns to history. |

Item lists contain eight entries per page. An entry shows quantity, custom name or readable item name, and snapshot slot when known. Known vanilla items can show their icon. Selecting an entry opens type identifier, remaining durability, enchantments, and up to two abbreviated lore lines. Custom items without a known icon remain fully usable as text entries.

## Recovery preferences

![HUD mode, death marker range and item highlights.](screenshots/recovery-preferences-menu-1.png)

*HUD mode, death marker range and item highlights.*

![Scanner, echo cues, auto-clear, arrival dismissal and target protection.](screenshots/recovery-preferences-menu-2.png)

*Scanner, echo cues, auto-clear, arrival dismissal and target protection.*

![History limit, Relight death beacon and Use pack defaults.](screenshots/recovery-preferences-menu-3.png)

*History limit, Relight death beacon and Use pack defaults.*


Clicking a setting cycles immediately to its next value. Personal values persist for that player in that world and override the corresponding pack default.

| Button | Values in cycle | Default and effect |
|---|---|---|
| **HUD** | held → inventory → off | **held**. Full HUD while held. Inventory adds basic coordinates whenever the compass is in the main inventory. Off suppresses action-bar recovery text. |
| **Death marker range** | Off → 64 → 128 → 256 → 512 | **256**. Maximum 3D distance at which the held compass emits the 160×0.75-block private beam. Does not load chunks. |
| **Item highlights** | priority → all → off | **priority**. Priority emphasizes valuable items and limits common-item pulses. All pulses every attributed loaded drop within range. Off emits no item pulses. |
| **Nearby scanner** | ON / OFF | **ON**. Updates the loaded attributed-stack count and enables **Nearby tracked drops** while held and nearby. |
| **Echo cues** | ON / OFF | **ON**. Controls the eight-block arrival sound and confirmed-completion sound. |
| **Auto-clear confirmed recovery** | ON / OFF | **ON**. Clears only after closed, complete attribution and matched owner pickups account for every expected item. Missing entities alone never qualify. |
| **Dismiss on arrival (8 blocks)** | ON / OFF | **OFF**. When enabled, reaching the site dismisses it immediately. This is independent of item recovery. |
| **Protect target after empty death** | ON / OFF | **OFF**. ON retains an earlier unresolved recovery when a later death has a complete empty inventory snapshot or no usable snapshot, instead of tracking the new death. |
| **History limit** | 5 → 10 → 20 → 50 | **10**. Controls retained deaths. Reducing it asks for confirmation; oldest unselected records are pruned while the active target is retained. |
| **Relight death beacon** | — | Undoes the silence from returning to within 3 blocks of the active target's beacon. |
| **Use pack defaults** | — | Clears every personal recovery override. It does not alter the global dropped-item deletion override. |
| **Back** | — | Returns without another change. |

## Behavior Pack gear settings

These are world defaults chosen when configuring the Behavior Pack. Personal recovery preferences can override them.

| Gear setting | Default | Result when enabled |
|---|---|---|
| **Pause dropped item deletion** | OFF | Protects all loaded dropped item entities in all three vanilla dimensions from timing out through periodic refresh. This is a global world feature. |
| **Enable basic HUD with compass anywhere in inventory** | OFF | Changes the personal default HUD from held to inventory. |
| **Disable death-site echo marker** | OFF | Changes the default marker range from 256 to Off. |
| **Disable death-item highlighting** | OFF | Changes the default highlights from Priority to Off. |
| **Disable nearby death-item scanner** | OFF | Changes the default scanner state to Off. |
| **Disable arrival and recovery sounds** | OFF | Changes the default Echo cues state to Off. |
| **Disable auto-clear after confirmed recovery** | OFF | Changes the default auto-clear state to Off. |
| **Enable protection of earlier targets after empty deaths** | OFF | Changes the default target-protection state to On. Off by default, a fresh death always becomes the tracked target immediately. |

Pack settings are read periodically, not only at startup. If a saved personal value exists, choose **Use pack defaults** before expecting a changed recovery default to affect that player.

## RecoverySettings operator menu

![The effective deletion setting and what controls it.](screenshots/operator-settings-1.png)

*The effective deletion setting and what controls it.*

![Operator actions, including World feature controls.](screenshots/operator-settings-2.png)

*Operator actions, including World feature controls.*


Rename an ordinary vanilla stick exactly `RecoverySettings`. Capitalization, leading/trailing spaces, and Minecraft formatting codes are ignored; the underlying item must still be `minecraft:stick`. Hold it and either interact with a block or stand then crouch. Only a current world operator can make changes.

| Button | What it does |
|---|---|
| **Dropped item deletion: ON/OFF — Switch…** | Toggles the effective world state. **ON** means vanilla despawning is active. **OFF** means the add-on refreshes loaded dropped items to prevent timeout. |
| **Use pack setting — Clear the saved menu override** | Removes the persistent world override so **Pause dropped item deletion** in the BP gear controls the feature again. |
| **World feature controls** | Opens all ten global recovery switches plus **Enable all recovery features**, **Disable all recovery features**, and **Back**. |
| **Recovery preferences** | Opens this operator's personal recovery preferences. It does not set other players' preferences. |
| **Close** | Makes no change. |

The naming can look inverted because the two controls phrase the same behavior from opposite sides: pack gear **Pause dropped item deletion = ON** produces operator status **Dropped item deletion = OFF**.

## World feature controls

Each switch is persistent and applies to every player. Turning a feature off does not delete saved history or personal preferences. Personal settings may further reduce an enabled feature, but cannot enable a world-disabled one.

| Button / command key | Default | Effect when OFF |
|---|---|---|
| **Death recording** / `deathRecording` | ON | No new exact records, snapshots, or attributed death drops are captured. Existing records remain. |
| **Respawn chat notices** / `respawnChat` | ON | Automatic coordinate, retained-target, and first-join messages are hidden. |
| **Recovery HUD** / `hud` | ON | Recovery action-bar text is hidden for all players. |
| **Death-site beacon** / `marker` | ON | The private 160-block beacon is not emitted. |
| **Dropped-item highlights** / `highlights` | ON | Attributed item pulses are not emitted. |
| **Nearby item scanner** / `scanner` | ON | Nearby stack counts and the live tracked-drop list are unavailable. |
| **Recovery sounds** / `sounds` | ON | Arrival and completion cues are silent. |
| **Automatic completion** / `autoClear` | ON | Recovery never finishes automatically; manual completion and dismissal still work. |
| **Earlier-target protection** / `targetProtection` | ON | Empty later deaths may replace an earlier selected gear recovery. |
| **Earlier-death estimator** / `estimator` | ON | New manual compass surveys and saved estimates are unavailable. Exact history remains. |

**Enable all recovery features** and **Disable all recovery features** change these ten switches together. They do not change **Dropped item deletion**.

## Commands and dedicated-server console

- `/andys_recovery:menu` opens the player menu.
- `/andys_recovery:deletion false|true` pauses or resumes normal dropped-item timeout.
- `/andys_recovery:feature <feature> false|true` controls one feature from the table; use `all` for all ten.
- `/andys_recovery:status` reports every effective world state.

Dedicated-server console uses the same names without `/`. All commands declare `cheatsRequired: false`. The three administrative commands require an operator or the actual server console; command blocks are rejected.
