# Playtest handoff · Stud Grove

A **handoff** records enough detail for the next person or AI assistant to continue the work. This one covers Stud Grove, the survival map in DeadZone. I adapted it from my release notes.

**Release status** — Published to the survival map and confirmed in Roblox version history.

## Opening encounter

The player fights the pilot before the camp tutorial begins. I checked the sequence on desktop and in a phone simulation with the screen turned sideways.

- Defeated the pilot with the starter bat and let the encounter time out in a separate run.
- Died and respawned during combat. Tried skipping the intro and the tutorial separately.
- Reviewed the camera transition frame by frame. The view returned to gameplay without a jump.

## Dropped materials

| Action | Result |
| --- | --- |
| Drop 15 pieces at one location | Zero overlaps measured |
| Take 15 pieces out of storage while standing still | Zero overlaps measured |
| Feed metal to the crafting bench and wood to the campfire | Both interactions worked |

I checked the console, the panel in Roblox Studio that displays errors and other messages. It showed no new messages during these tests.

## Checks to carry forward

- Repeat the encounter with multiple players and on a live server.
- Check the controls with a gamepad and on a physical phone. Try holding the phone upright, too.
- Repeat the material tests on steep and crowded terrain.

[Back to the vault examples](README.md) · [DeadZone case study](../../docs/deadzone.md)
