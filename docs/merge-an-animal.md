# Merge an Animal

Merge an Animal is a separate Roblox project with a pixel-art collection and progression loop. Players merge animals, unlock worlds, and prestige for permanent bonuses. The December 2026 notes record 44 main progression tiers across ten worlds and 59 animal designs including weekend-trip content.

| Area | Work documented in the vault |
| --- | --- |
| Game loop | First-time tutorial, merges, crates, world unlocks, prestige, offline income, and the Animal Book. |
| Collection and social play | Cosmetics and variants, daily quests, weekend trips, farm visits, gifts, and friend bonuses. |
| Art and presentation | Local utilities for animated animal sprites, store icons, and cover art, plus Krita workflows and documented trailer cuts. |
| Testing and telemetry | In-Studio developer controls, server-logic pacing simulations, and analytics funnels for progression and onboarding. |

## Testing the impact of Auto Merge

When Auto Merge began operating across worlds, late-game progression accelerated. I used the same server logic as the game to simulate several player profiles before and after a pacing adjustment. That gave me a way to compare outcomes with the assumptions held steady.

| Simulated profile | Late-world unlock before cross-world Auto Merge | With cross-world Auto Merge | After tuning |
| --- | --- | --- | --- |
| Typical free player, one hour per day | Day 23–24 | Day 21–22 | Day 22–23 |
| Relaxed player, half an hour per day | Day 44 | Day 33 | Day 35 |

The adjustment put the typical profile close to the previous pace while preserving much of the benefit for the relaxed profile. These figures come from scripted player behavior. I planned to compare the projections with world-unlock telemetry once the game was live.

## Making art and QA repeatable

Local tools generated animal animation frames and supporting graphics, and Studio developer controls opened specific unlock sequences for review. That let me change a sprite or transition and inspect the result without manually replaying hours of progression. The vault links the asset workflow, pace report, analytics plan, and known issues from a short entry note.

The portfolio snapshot covers an unpublished Studio draft with a working core loop and Studio save persistence. Live saving, live leaderboards, and a real-phone pass remained open in that snapshot.
