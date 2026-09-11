# Getting started

Open the 0.3.7 .mcaddon with Minecraft Bedrock 26.30+, enable its linked Behavior and Resource Packs and enter the world. On mobile, use Open/Share to Minecraft. Console players can join a configured Realm or server; hosted-world workflows still require playtest for this build.

In the BP gear, **Pause dropped item deletion** defaults OFF. Both manifests declare the add-on product type, the Resource Pack declares Vibrant Visuals PBR support, stable Script API modules are used, and no experiment or cheat is required. Native achievement behavior remains on the playtest checklist.

After a recorded death, read the respawn chat and hold a Recovery Compass to navigate. Stand, then crouch to open the menu. **Death history** selects an older target; **Active recovery** opens snapshot, nearby drops, unaccounted items, and finish/dismiss actions; **Recovery preferences** changes your display and effects. See [Menus and settings](Menus-and-Settings) for every option.

Operators rename a vanilla stick **RecoverySettings**, hold it, then crouch or interact with a block. **Dropped item deletion OFF** enables world-wide despawn protection; ON restores normal ageing. **Use pack setting** clears the saved world override. **World feature controls** provides ten independent global recovery switches plus enable-all and disable-all actions.

Players may use `/andys_recovery:menu`. Operators can use `/andys_recovery:deletion false|true`, `/andys_recovery:feature <feature> false|true`, and `/andys_recovery:status`; dedicated-server console omits the slash. Command blocks cannot configure or inspect settings.

Deaths before installation have no recorded XYZ. The optional **Estimate an earlier death** tool uses your visual compass alignment: in the dimension where the needle is steady, align it straight ahead, crouch to record, move 50–100 blocks sideways and repeat. A third reading checks consistency. Estimates supply approximate X/Z only, with Y unknown; the add-on cannot read or validate the needle itself.

Updating from 0.1.0 retains pack identities and deletion settings, and migrates the recorded latest death once. Metadata that was not originally captured remains unknown.

## First recovery walkthrough

1. After respawning, obtain or retrieve a vanilla Recovery Compass. The add-on does not give one automatically.
2. Hold it. Turn toward the relative arrow in the action bar. Compare the horizontal distance with the `↑`/`↓` height difference when searching caves.
3. If the target is in another dimension, use the named destination and optional Overworld/Nether portal equivalent as planning guidance.
4. Enter the correct dimension and move inside your chosen marker range. Look for the private cyan beam.
5. Within 32 blocks, watch the tracked-stack count and cyan item pulses. Open **Active recovery → Nearby tracked drops** for the loaded item list.
6. After collecting items, open **Items not yet accounted for**. Listed entries are uncertain, not a promise that they remain on the ground.
7. Let conservative pickup evidence auto-clear the target, choose **Mark recovery complete**, or choose **Dismiss target**. The record stays in history.

For chain deaths, open **Death history** and look for the `▶` active entry. With target protection enabled, a later empty death normally does not replace an earlier unresolved equipment recovery.

## Before relying on despawn protection

Read [Dropped-item despawn protection](Dropped-Item-Despawn-Protection). It refreshes loaded item entities about once per minute; it does not prevent fire, lava, explosions, the void, collection, commands, or other add-ons. Large farms can accumulate items and affect performance.
