# DeadZone

DeadZone is a Roblox survival game with a lobby and a separate survival map, Stud Grove. The project gave me a way to use AI across onboarding, combat, inventory, UI, environment design, and release operations while tracking which place each change belonged to.

| Area | Work documented in the vault |
| --- | --- |
| Onboarding and progression | Opening encounter and tutorial sequencing, first-night class unlock, class XP, daily orders, daily rewards, and quest board iteration. |
| Survival gameplay | Zombie movement and combat overhaul, physical pickups and carrying, dropped-material placement, and crafting interactions. |
| UI and world design | Desktop and mobile HUD, class armory previews, stud-style UI references, and voxel environment and landscaping guides. |
| Release and presentation | Place-specific draft and live records, playtest captures, documented test limits, and multiple thumbnail candidates for later comparison. |

## Getting the opening encounter into the tutorial flow

I wanted the crash pilot encounter to happen before the camp tutorial. The player needed a clear handoff from the cinematic to combat, then into the tutorial. The implementation also needed a way to continue if the encounter timed out or the player skipped an introductory step.

I used the handoff to capture what the Studio tests actually covered. The documented checks included winning the fight, waiting out the encounter, dying and respawning, skipping the intro or tutorial, and running the sequence in a simulated landscape phone layout. The camera transition was reviewed frame by frame. The release was confirmed in Roblox version history. Physical-device, controller, and multiplayer checks remained open for that change.

## Turning a loot problem into a regression check

Dropped materials could land on top of one another. I defined success as visible separation across several ways of putting items back into the world, with existing crafting and campfire interactions preserved. The playtest covered 15 items dropped in one spot and a separate test of 15 items taken out of storage while standing still. The handoff also recorded checks for placing materials on other materials, feeding the crafting bench, and adding wood to the campfire.

I use this form of evidence to resume work or decide whether a change is ready to release. It keeps the intended result, the actual checks, and the remaining scenarios together. [See the adapted handoff](../examples/vault/playtest-handoff.md).
