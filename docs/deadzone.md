# DeadZone · Designing for the first minute

DeadZone is a Roblox survival game. Players choose a class in the lobby and enter Stud Grove, where a crash leads into combat, scavenging, and crafting. The two places have separate release histories. I track each one in Obsidian so an agent can tell which build a playtest covered.

## One objective at a time

The crash pilot used to approach during the first tutorial step. That gave the player two competing instructions right after the crash. I moved the encounter ahead of the camp tutorial and made the transition the focus of the test.

> **Example brief, adapted from my notes**
>
> Show the pilot getting up. Give the player control for the fight. Hold the camp instructions until the encounter ends. Check what happens if the player ignores the pilot, dies, or skips ahead.

A clean win only tests one path. I also wanted to know whether a player could get stuck.

| Question | Studio check |
| --- | --- |
| Can players get through the encounter? | Defeat the pilot with the starter bat, then run a separate test that lets the encounter time out. |
| Can the sequence recover? | Die and respawn during combat. Try skipping the intro and the tutorial separately. |
| Does the camera give control back smoothly? | Inspect the transition frame by frame and check the fight on desktop and a simulated phone in landscape. |

The camera returned to gameplay without a visible jump. I confirmed the release in Roblox version history and kept physical devices, controllers, and multiplayer on the follow-up list.

## A regression test for dropped loot

When several materials landed in the same spot, one piece could hide another. I wanted the fix to work whether the player dropped an item directly or emptied a bag while standing still.

| Test | Observed result |
| --- | --- |
| Drop 15 pieces at one location | Zero overlaps measured |
| Take 15 pieces out of storage without moving | Zero overlaps measured |
| Put metal into the crafting bench and wood into the campfire | Both interactions still worked |

The last check mattered because spreading objects apart could move them away from where a player intended to use them. The next test would repeat the placement checks on steep or crowded ground.

## Other work on DeadZone

- **Progression and combat** — first-night class unlocks, class XP, daily orders, daily rewards, and zombie movement and attacks.
- **Interface and environment** — mobile inventory controls, class previews, quest board layouts, and guides for voxel landscapes and architecture.
- **Release review** — separate draft and live records for each place, playtest captures, and thumbnail candidates for comparison.

[Read the playtest handoff](../examples/vault/playtest-handoff.md) · [See the AI workflow](workflow.md) · [Back to the portfolio](../README.md)
