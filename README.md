# Building Roblox games with AI

I use vibe coding to go from a player experience I can describe to a game I can playtest. Obsidian carries the design and project memory, VS Code is where I work with local files, and the Model Context Protocol (MCP) gives my agents access to Roblox Studio. I make the design calls, define what a successful change looks like, and decide when it is ready to ship.

This portfolio follows two Roblox projects and the workflow I built around them. The examples are selected adaptations from my Obsidian vault.

| Project | What I built | What I verified |
| --- | --- | --- |
| **DeadZone** | A survival game with a lobby, the Stud Grove survival map, a crash-opening sequence, class progression, daily rewards, and physical loot interactions. | Shipped changes across both places, with Studio regression checks, simulated mobile checks, and Roblox version-history confirmation for documented releases. |
| **Merge an Animal** | A pixel-art merge game with 44 main progression tiers across ten worlds, a tutorial, prestige, offline income, seasonal trips, and an asset-generation pipeline. | Verified the core loop and save persistence in Studio. Used simulated players running the game’s server logic to measure progression. Live persistence and leaderboards were still open in the documented draft. |

## How the tools fit together

```mermaid
flowchart LR
    A[Obsidian vault] -->|Task brief and handoff| B[Claude, Gemini and Codex]
    C[VS Code and terminal] <-->|Local notes, utilities and diffs| B
    B -->|Roblox Studio MCP| D[Roblox Studio]
    D -->|Playtest and console evidence| A
    A -->|Release decision| E[Save draft or publish with approval]
```

I start with the player goal and a concrete acceptance check. The agent reads the relevant vault note, finds the affected system in Studio, and makes a scoped change. I use playtests and console output to verify behavior, then log what passed, what is still open, and who owns the next step. The same handoff lets another model resume the work without replaying the session.

I work with current Claude and Gemini model families alongside Codex. I match reasoning effort and context to the task, keep prompts stable for cache reuse, and use focused searches, RTK, and Headroom to control how much output reaches the model.

- [Workflow, model selection, and token budget](docs/workflow.md)
- [DeadZone case study](docs/deadzone.md)
- [Merge an Animal case study](docs/merge-an-animal.md)
- [Selected Obsidian examples](examples/vault/README.md)

Project status reflects my December 2026 notes. This repository publishes the workflow and its evidence. Game source, Studio files, private release records, and the full vault stay in my private workspace.
