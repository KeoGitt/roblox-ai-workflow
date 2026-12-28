# Merge an Animal · Balancing ten worlds

In this pixel-art Roblox game, players combine animals, unlock worlds, and restart their farms for permanent bonuses. The main progression has **44 animal tiers across ten worlds**. Weekend trips bring the total to **59 animated animals**.

## When automation changes the pace

**Auto Merge** combines matching animals for the player. I expanded it to work across every world at once. That made the later worlds arrive sooner. I wanted to bring the pace back toward the original target for a typical player while keeping the feature useful for people who play shorter sessions.

I compared two player profiles with different habits and let a program make their moves. The game’s own rules determined what they earned and when they could unlock **Toy Box**, the final world. I kept each profile’s habits the same across three versions of the game.

| Simulated player | Original pace | Auto Merge across worlds | After tuning |
| --- | ---: | ---: | ---: |
| Typical · 60 minutes a day | Day 23–24 | Day 21–22 | **Day 22–23** |
| Relaxed · 30 minutes a day | Day 44 | Day 33 | **Day 35** |

The profiles also differed in how they played. The typical player took about three seconds per manual merge and restarted a farm when that would open a world. The relaxed player took about five seconds and waited until progress was blocked.

**My decision** was to keep the smaller increase in late-game prices. It brought the typical profile close to the original pace. The relaxed profile kept a nine-day gain because automation handled more of the merges that player would have missed. Pushing both profiles back to their old targets would have slowed the typical player too much.

These are simulation results. The next check is to compare them with world-unlock times from live players, grouped by time spent playing.

## Reviewing art without replaying the game

I use tools on my computer to draw each frame of an animal’s animation and package the images for Roblox Studio, the game editor. I can preview one animal’s walk, landing, or trick, then use Studio’s developer controls to jump straight to the world-unlock sequence. That makes it practical to review a late-game animation without spending weeks reaching it.

I used the same project notes to track the tutorial, offline earnings, cosmetics, daily quests, farm visits, gifts, and weekend trips. In Obsidian, my note-taking app, I linked the simulation report to a plan for measuring how long real players take to reach each world.

**December 2026 status** — Players could merge animals, unlock worlds, and return to a saved farm in Studio. The game was still unpublished. I still needed to test saving and leaderboards on live servers and play on a physical phone.

[See the AI workflow](workflow.md) · [Back to the portfolio](../README.md)
