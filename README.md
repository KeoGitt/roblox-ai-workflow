# Building Roblox games with AI

I use Claude, Gemini, and Codex to build two Roblox games. My part starts with a design decision and a way to test it. When a player drops a pile of loot, can they pick out each piece? When a feature speeds up a game, which players benefit most?

For me, **vibe coding** starts with questions like these. I describe the experience, give an agent the relevant project notes and tools, then use playtests and simulations to decide what to keep.

## Two decisions from my games

### [DeadZone · Making dropped loot usable](docs/deadzone.md)

In this survival game, materials could land on top of each other. I tested two ways of placing 15 items in one spot. **Both tests measured zero overlaps.** I also checked that players could still feed wood to the campfire and metal to the crafting bench. The change shipped in the survival map.

### [Merge an Animal · Balancing ten worlds](docs/merge-an-animal.md)

Auto Merge sped up progression across worlds. After tuning, a simulated player spending an hour a day reached the final world around **day 22–23**, close to the original day 23–24. A more relaxed profile still reached it nine days earlier than before. A further slowdown would have pushed the first profile past my target.

## From Obsidian to a playable build

```mermaid
flowchart TD
    A["Obsidian · player goal and test"] --> B["AI agent · scoped task"]
    B <-->|Local files and tools| C["VS Code and terminal"]
    B <-->|Studio MCP| D["Roblox Studio · edit and playtest"]
    D --> E["Review results and decide what ships"]
    E -->|Record results and open checks| A
```

I use the **Model Context Protocol (MCP)** to connect an agent to Roblox Studio. Obsidian gives the next session a record of what changed, what passed, and what still needs testing. I keep game source and the full vault private.

- [How I choose models, coordinate agents, and manage token use](docs/workflow.md)
- [Three adapted Obsidian notes for planning, coordination, and playtesting](examples/vault/README.md)

*Project snapshot · December 2026. DeadZone had published releases. Merge an Animal was an unpublished Studio build.*
