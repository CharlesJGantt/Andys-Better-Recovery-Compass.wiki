# Andy's Better Recovery Compass

![Andy's Better Recovery Compass](https://raw.githubusercontent.com/CharlesJGantt/Andys-Better-Recovery-Compass/main/Andys-Better-Recovery-Compass-Hero-16x9-FINAL.png)

Version **0.3.7** turns the vanilla Recovery Compass into a complete recovery guide: selectable death history, direction and height guidance, a 160-block private emissive echo beacon, attributed death-item highlighting, nearby stack scanning, inventory snapshots, recovery accounting, and optional world-wide dropped-item despawn protection. It adds full operator and dedicated-server controls, achievement-friendly add-on declarations, and Vibrant Visuals PBR texture sets. Native Minecraft playtesting remains pending.

Import the add-on, enable both linked packs, then die once while it is active. Hold a Recovery Compass to follow the HUD; stand and crouch once while holding it to open history, item details, and preferences. Operators configure global despawn protection and every recovery system with a stick named **RecoverySettings**.

## Choose the guide you need

- [Getting started](Getting-Started)
- [Recovery HUD and navigation](Recovery-HUD-and-Navigation) explains every HUD field, the direction arrow, vertical guidance, portal conversion, the 160×0.75-block beacon, and arrival behavior.
- [Menus and settings](Menus-and-Settings) documents every main-menu, death-record, history, preference, pack-gear, and operator-menu option.
- [Death history and item tracking](Death-History-and-Item-Tracking) explains snapshots, authoritative drop attribution, item priorities, unaccounted items, pickups, and automatic completion.
- [Dropped-item despawn protection](Dropped-Item-Despawn-Protection) explains the world toggle, refresh cycle, limitations, interactions, and performance responsibilities.
- [Earlier-death estimation](Earlier-Death-Estimation) gives the complete two/three-bearing procedure for a vanilla death from before installation.
- [Features and configuration](Features-and-Configuration)
- [Compatibility and troubleshooting](Compatibility-and-Troubleshooting)
- [License and creator permissions](License-and-Creator-Permissions)

## The normal recovery loop

1. The add-on observes a player death and records its location, context, and a recent inventory/equipment/XP snapshot.
2. Source-player drop events identify item entities that actually came from that death. Nearby litter and mob drops are excluded.
3. After respawn, chat prints the death coordinates. The new death enters that player's persistent history.
4. Holding a Recovery Compass shows the selected target's direction, distances, height difference, coordinates, dimension, and elapsed time.
5. Inside the configured marker range, a private cyan beam marks the site. Inside 32 blocks, attributed drops receive private pulses and appear in the scanner.
6. Matched owner pickups reduce **Items not yet accounted for**. Confirmed complete recovery can clear automatically; ambiguous recoveries wait for the player to confirm.
7. Chain deaths stay in history. An empty later death can leave the earlier equipment-bearing target selected.

The native compass needle still follows Minecraft's latest death. Selecting an older history entry changes the enhanced HUD, beam, and scanner.

For support, include your Bedrock/add-on versions, device, other packs, settings, reproduction steps and Content Log errors. Use the official distribution page once available or [AndyTheMakerMC.xyz](https://andythemakermc.xyz).
