# How I work with AI in Roblox Studio

I keep the design brief, the implementation, and the test results connected across sessions. A short Obsidian note tells the next agent which decision I made and where to look for evidence.

## A task from start to finish

Here’s how I’d turn the dropped-loot problem in [DeadZone](deadzone.md) into a task for an agent.

1. **Write the acceptance check in Obsidian.** Start on clear ground, take 15 materials out of storage without moving, and measure whether any overlap. Include a check that the campfire still accepts wood.
2. **Choose the right place.** Check the [coordination note](../examples/vault/ai-coordination.md) and match the Studio session to the survival map. One agent owns edits to a place through the end of its playtest.
3. **Trace the behavior.** Through Roblox Studio’s Model Context Protocol (MCP) server, search for where items return to the world. Read the relevant lines and check which interactions share that behavior.
4. **Test the change.** Run the storage test and a separate direct-drop test. Check crafting and campfire interactions, then inspect the console. Keep a list of conditions that still need testing.
5. **Record the result.** Update the [handoff](../examples/vault/playtest-handoff.md) with measurements, open questions, and draft status. I decide when to publish and confirm the release in version history.

I use **VS Code and the terminal** to review local Markdown, utilities, and diffs. For Merge an Animal, the game scripts and instances live in Studio. The local workspace holds supporting tools such as the animal art generator and pacing simulator.

[Roblox Studio MCP guide](https://create.roblox.com/docs/studio/mcp) · [MCP in VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers)

## Choosing models and coordinating work

I work with Claude, Gemini, and Codex. I give each assistant a player goal, a bounded task, and a way to check the result. In Merge an Animal, Claude Code imports the shared project rules from `AGENTS.md`. In DeadZone, Claude and Codex use the same place ownership table. That lets one agent review reference material while another runs a playtest.

For model selection, I match the reasoning budget to the decision. A focused UI fix starts with the affected control and one visual check. A bug that crosses combat, camera control, and tutorial state warrants a deeper trace and several ways through the encounter.

| Model options I consider | Task I’d use to evaluate them |
| --- | --- |
| Claude Opus 5.6 and Sonnet 5.6 | Compare a cross-system debugging task with a narrow implementation task. Check which paths each model tests and how much follow-up it needs. |
| Gemini 4 Carbon and Neon | Give each the same visual reference and Studio capture. Check whether it spots the layout issue and proposes a test that would catch it again. |

These are examples from the December 2026 model catalogs. My project notes identify the assistant on major changes, but they don’t consistently record the exact model version.

[Anthropic model guide](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) · [Google AI Studio model catalog](https://aistudio.google.com/docs/models)

## Managing token use

**A measured example from my vault** — The DeadZone handoff contained 61 sections and 74,837 characters. The section covering the pilot encounter and dropped materials took 2,831 characters. Selecting just that section reduced the handoff text by **96.2%** while retaining the test results and open checks.

I counted characters after normalizing line endings. Token counts and costs depend on the model, the remaining prompt, and cache usage.

| Where context grows | How I limit it |
| --- | --- |
| Long scripts and notes | Search first. In Studio I use `script_grep` to locate a symbol, then `script_read` for the relevant lines. I expand the search when another system shares the behavior. |
| Repeated instructions | Keep reusable instructions and prompt prefixes stable for caching. Put changing dates, decisions, and progress in the handoff. |
| Terminal and tool output | Use RTK for supported shell commands and local Headroom compression for larger results. Retrieve the original for exact edits and verification. |
| Playtests and screenshots | Group related checks into one run when possible. Use a screenshot for layout and video for motion or timing. |

[RTK](https://github.com/rtk-ai/rtk) · [Headroom](https://github.com/headroomlabs-ai/headroom) · [Back to the portfolio](../README.md)
