# Building Roblox games with AI

Imagine emptying a bag of wood in a survival game and seeing what looks like a single piece. In my game, DeadZone, supplies could land on top of each other. How would I know if an AI’s fix worked?

I dropped 15 pieces in one place. In a separate test, I took 15 pieces out of storage without moving. **Both tests measured zero overlaps.** I also checked that players could still put wood in a campfire and metal in a crafting bench.

That’s how I approach **vibe coding**. I describe what a player should be able to do in everyday language, work with AI to change the game, and decide whether the result holds up when I play it.

## How the tools fit together

| Tool | What it is | How I use it |
| --- | --- | --- |
| **Obsidian** | A note-taking app. A *vault* is a folder of notes I can link together. | I link a design decision to its test results so I can pick up the work in a new AI session. |
| **Claude, Gemini, and Codex** | AI assistants I use for development. An *agent* is an assistant that can use tools to carry out a task. | I give the agent a goal, the relevant notes, and a test that could reveal a mistake. |
| **Visual Studio Code (VS Code)** | An editor for code and text files. | I review changes to my notes and the tools I use to generate art and simulate players. |
| **Model Context Protocol (MCP)** | A standard way for an AI assistant to use tools in another application. | It lets a connected agent inspect the open game, edit scripts, and run tests in Roblox Studio. |
| **Roblox Studio** | The app for building and playing Roblox games during development. | I check what players see, try unusual actions, and review errors before deciding what to publish. |

## Two games, two kinds of evidence

### [DeadZone · Testing what a player can do](docs/deadzone.md)

The supplies fix shipped in DeadZone. I also redesigned the opening so players could focus on a fight before the tutorial began. Testing meant trying to break that sequence by skipping ahead, dying, or ignoring the enemy.

### [Merge an Animal · Testing weeks of progress](docs/merge-an-animal.md)

I used computer-controlled players to estimate how long it would take to unlock the last of ten worlds. After I adjusted prices, a simulated player spending 30 minutes a day reached it on **day 35 instead of day 44**. The one-hour-a-day player stayed close to the original pace. These were simulations of an unpublished build.

## Explore the workflow

- [Follow one AI task from the first instruction to the release decision](docs/workflow.md)
- [Browse three sample Obsidian notes](examples/vault/README.md)

*December 2026 project snapshot. I’ve shared selected notes and test results here. The game source and full vault are private.*
