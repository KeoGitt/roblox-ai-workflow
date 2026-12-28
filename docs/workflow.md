# My AI development workflow

## From an idea to a Studio build

| Tool | How I use it |
| --- | --- |
| **Obsidian** | Each game has a `Start Here` note that points to the current status, handoff, bugs, and relevant system notes. I link directly to the section that can answer the next question. A system note ties the intended behavior to a test a player can perform. |
| **VS Code and terminal** | I inspect and edit local Markdown, agent instructions, and supporting utilities. The local workspace gives me a place to review changes and run commands alongside Studio. |
| **Roblox Studio and MCP** | The MCP connection lets an agent inspect the selected Studio place, search scripts, read relevant ranges, and collect playtest evidence. For Merge an Animal, scripts and game instances live in Studio. Local files support the workflow and art pipeline. |
| **Claude, Gemini, and Codex** | I use multiple model families under the same task brief and acceptance criteria. Claude is recorded in the DeadZone release handoffs. Claude Code reuses the Merge project instructions through `CLAUDE.md`, and Codex has its own working defaults and project task guidance. |

See [Roblox Studio MCP](https://create.roblox.com/docs/studio/mcp) and [MCP servers in VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers).

1. **Define the change.** State the player-facing outcome and the smallest test that would prove it works.
2. **Route the work.** Open the relevant note, check which agent owns the place, and identify the right Studio session before touching anything.
3. **Inspect and edit.** Search for the affected behavior, read the smallest useful range, then expand to adjacent callers when the change crosses a system boundary.
4. **Verify in context.** Run the affected entry point, inspect the console, and add a device or multiplayer check when the result depends on it.
5. **Record and release.** Update the handoff with the result, remaining checks, and draft status. Publishing is a separate decision that I authorize explicitly.

DeadZone’s coordination note gives each place one AI writer at a time. Agents claim their scope before changes, avoid interfering with each other’s playtests, and re-read shared notes before updating them. That makes it practical to run independent tasks across agents without overwriting work in progress. [See the adapted coordination note](../examples/vault/ai-coordination.md).

## How I choose models

I use Claude and Gemini alongside Codex and follow the current model catalogs. I use the task’s complexity to set the reasoning budget, with more effort for architecture, cross-system debugging, or ambiguous behavior, and a faster pass for a targeted change or bounded lookup. For visual work, I specify what to inspect in the reference and what I expect to see in Studio.

| Model catalog | Examples from the current lineup | Where I would evaluate them |
| --- | --- | --- |
| Claude | Opus 5.6 and Sonnet 5.6 | Opus for long-running coding and cross-system work. Sonnet for scoped implementation and review. |
| Gemini | Gemini 4 Carbon and Gemini 4 Neon | Carbon for deeper reasoning across code and visual references. Neon for faster iteration on a scoped task. |

These model names describe the provider lineups at the time of review. The project handoffs record the assistant where known. When recording a model comparison, the useful details are the exact model, the task, the effort setting, and the evidence that passed.

Sources for current model availability and positioning are the [Claude model selection guide](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) and [Google AI Studio model catalog](https://aistudio.google.com/docs/models).

## How I control token usage

| Practice | What it changes |
| --- | --- |
| **Search before reading** | Use a known entry point for simple tasks. For Studio code, use `script_grep` before `script_read` and open only the relevant lines. Search long build prompts, changelogs, and handoffs by topic. |
| **Keep instructions stable** | Keep reusable instructions and prompt prefixes stable so provider-native caching can reuse them where supported. Keep dated status and decisions in project notes. The Merge project’s Claude instructions import the shared `AGENTS.md` so both clients can use the same rules. |
| **Compress shell and tool output** | Prefix supported shell commands with RTK. Use local Headroom compression for larger tool output and coding context. Open the original when exact text matters for an edit or a verification step. |
| **Budget the reasoning** | Use lower effort for a known change, medium effort for ordinary implementation, and higher effort for complex debugging or architecture. Keep any delegated lookup bounded and reuse the verified result. |
| **Keep validation focused** | Combine related checks into one playtest where practical. Use a screenshot for a visual check and capture video when movement or timing is the behavior under test. |
| **Save the handoff** | Record the latest state, decision, test evidence, and next action. Resume from that note instead of loading a full chat transcript. |

I describe these as workflow controls because their savings depend on the task and the client. A useful measurement would compare the same task and validation outcome with and without each control, including input, cached input, output, and retries.

Tools: [RTK](https://github.com/rtk-ai/rtk) and [Headroom](https://github.com/headroomlabs-ai/headroom).
