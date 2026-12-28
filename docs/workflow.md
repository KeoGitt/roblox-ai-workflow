# How I turn a game idea into an AI task

I use **Obsidian**, a note-taking app, to give each AI session a starting point. My **vault** is a folder of linked notes. Each game has a “Start Here” page that points to the current design, known bugs, and the last round of tests.

For example, if I ask an AI assistant to work on dropped supplies in DeadZone, I can point it to a short note explaining how the player should be able to use each item. The next session can follow the link to what happened when we tested it.

## What I ask the AI to do

> **Example instruction adapted from my notes**
>
> Stand on clear ground and take 15 materials out of storage without moving. Check whether any overlap. Repeat by dropping the pieces directly. Then make sure the campfire still accepts wood. Record the results separately and flag anything you couldn’t test.

The last part is important. A fix that spreads materials apart could also push wood away from a campfire. I want the test to catch both outcomes.

```mermaid
flowchart TD
    A["Obsidian · describe the player goal"] --> B["AI agent · inspect the relevant code"]
    B -->|Studio tools via MCP| C["Roblox Studio · change and test the game"]
    C --> D["I review results and decide what ships"]
    D -->|Save results and open questions| A
```

An **AI agent** is an assistant that can take actions through tools. **MCP** stands for Model Context Protocol. It gives the assistant a standard way to call tools in **Roblox Studio**, the editor where I build and test the game. The agent can search the game’s scripts, read the part that places items on the ground, and run a playtest.

I use **Visual Studio Code (VS Code)** to review text and code files on my computer. A **terminal** is a window where I type commands to run tools. For Merge an Animal, I can review the program that simulates players in VS Code and use Studio to check the same game from a player’s point of view.

[Obsidian’s guide to vaults](https://help.obsidian.md/vault) · [Roblox’s guide to Studio and MCP](https://create.roblox.com/docs/studio/mcp) · [VS Code documentation](https://code.visualstudio.com/docs)

## How I coordinate different assistants

I use Claude, Gemini, and Codex. A **model** is the AI system behind an assistant. Different models can vary in speed, cost, and how well they handle a particular problem. I judge them by the work I can verify.

| Task | What I look for | Models I’d compare |
| --- | --- | --- |
| Debug the opening fight | Does the assistant trace how combat, the camera, and the tutorial interact? Does it test what happens if the player skips ahead? | Claude Opus 5.6 and Sonnet 5.6 |
| Review a phone layout | Given a reference image and a game screenshot, can the assistant spot a prompt covering a control and suggest a way to check the fix? | Gemini 4 Carbon and Neon |

These are examples from the December 2026 model catalogs. My project notes record the assistant on major changes, but they don’t consistently identify the exact model version.

I also set rules for working across sessions. In Merge an Animal, Claude Code reads the same project instructions as Codex from a shared text file called `AGENTS.md`. In DeadZone, only one assistant edits a given area of the game at a time. Another can review screenshots while the first runs a test. A **handoff** is the short note that tells the next session what passed, what changed, and what still needs work.

[See the coordination example](../examples/vault/ai-coordination.md) · [Read the handoff](../examples/vault/playtest-handoff.md) · [Claude models](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) · [Gemini models](https://aistudio.google.com/docs/models)

## How I manage token use

**Context** is the information the AI has available while working, such as my instructions, project notes, and test results. Models process text in small pieces called **tokens**. A long file can use up room the model could use for the code and test results that matter to the task.

For the dropped-loot review, I measured how much text I could leave out by following a link to one section of my DeadZone handoff.

| Material selected | Characters |
| --- | ---: |
| Full handoff, 61 sections | 74,837 |
| Section covering the pilot fight and dropped materials | 2,831 |

That’s **96.2% less text** from this file, with the test results and open questions still included. I counted characters using consistent line endings. The actual token count and cost depend on the model and the rest of the conversation.

I use the same principle throughout development.

- **Search before reading.** In Studio, I search for the relevant behavior and read the surrounding lines. I expand the search if another feature uses the same code.
- **Reuse stable instructions.** I keep project rules together and put changing details in the handoff. Where the AI service supports *prompt caching*, it can reuse work it already did on the identical opening part of a request.
- **Shorten tool output.** RTK condenses the text that terminal commands return. Headroom compresses longer results locally and lets me retrieve the original when I need exact wording or numbers.
- **Choose evidence that fits the question.** A screenshot can show two buttons overlapping. To check whether a camera jumps during a transition, I review the movement frame by frame.

[RTK](https://github.com/rtk-ai/rtk) · [Headroom](https://github.com/headroomlabs-ai/headroom) · [Back to the portfolio](../README.md)
