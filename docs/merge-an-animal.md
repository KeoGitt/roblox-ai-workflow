# Merge an Animal · Balancing ten worlds

In this pixel-art Roblox game, players combine animals, unlock worlds, and restart their farms for permanent bonuses. The main progression has **44 animal tiers across ten worlds**. Weekend trips bring the total to **59 animated animals**.

## When automation changes the pace

I expanded Auto Merge to work across every world. That made the later worlds arrive sooner. I wanted to bring the pace back toward the original target for a typical player while keeping the feature useful for people who play shorter sessions.

I ran simulated players against the game’s server logic. For each profile, I compared the day it reached **Toy Box**, the final world, across three versions of the economy.

| Simulated player | Original pace | Auto Merge across worlds | After tuning |
| --- | ---: | ---: | ---: |
| Typical · 60 minutes a day | Day 23–24 | Day 21–22 | **Day 22–23** |
| Relaxed · 30 minutes a day | Day 44 | Day 33 | **Day 35** |

The profiles also differed in how they played. The typical player took about three seconds per manual merge and restarted a farm when that would open a world. The relaxed player took about five seconds and waited until progress was blocked.

**My decision** was to keep the smaller increase in late-game prices. It brought the typical profile close to the original pace. The relaxed profile kept a nine-day gain because automation handled more of the merges that player would have missed. Pushing both profiles back to their old targets would have slowed the typical player too much.

These are simulation results. The next check is to compare them with world-unlock times from live players, grouped by time spent playing.

## Reviewing art without replaying the game

My local tools generate animation frames and pack the artwork for Studio. I can preview one animal’s walk, landing, or trick, then use Studio’s developer controls to jump straight to the world-unlock sequence. That makes it practical to review a late-game animation without spending weeks reaching it.

I used the same project notes to track the tutorial, offline earnings, cosmetics, daily quests, farm visits, gifts, and weekend trips. The vault also links the pacing report to the analytics plan so each projection has a follow-up check.

**December 2026 build status** — The core loop and save persistence worked in Studio. The build was unpublished. Live saving, live leaderboards, and a physical-phone playtest were still open.

[See the AI workflow](workflow.md) · [Back to the portfolio](../README.md)
