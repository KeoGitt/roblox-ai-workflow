# System note · Dropped materials

A **system note** describes one game feature. I start with the player’s goal and a way to test it, then add enough detail for an AI assistant to find the relevant part of the game. This example comes from DeadZone.

| Field | Example entry |
| --- | --- |
| Player goal | Pick out one piece of wood or metal from a pile of supplies. |
| Trigger | Drop an item or take several pieces out of storage while standing still. |
| Behavior | Each piece settles on nearby free ground. |
| Feedback | The player can see the pieces separately and select the one they want. |
| Where to look | Start with how carried items return to the ground. Check which other interactions use the same placement behavior. |
| Related checks | Confirm that metal still goes into the crafting bench and wood still goes into the campfire. |

## Playtest

Start on clear ground with 15 pieces in storage. Take them all out without moving. Measure overlaps, then repeat with direct drops. Record the two results separately in the [handoff for the next session](playtest-handoff.md).

[Next · AI coordination](ai-coordination.md) · [Back to the vault examples](README.md)
