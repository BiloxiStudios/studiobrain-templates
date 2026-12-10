---
template_version: '1.0'
template_category: entity
id: free_for_all
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- competitive_shooter
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Free For All
family: competitive_shooter
mode: free_for_all
tagline: Everyone is an enemy. Top the board.
inspired_by:
- Free-for-all arenas (UEFN)
- RIVALS FFA (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 8
round_count: 1
round_minutes: 8
respawn: instant
end_of_round: The player with the most eliminations wins.
core_loop:
- action: Spawn at a random point
  reward: A fresh loadout
- action: Eliminate anyone you see
  reward: Score and a health refill
- action: Respawn after being eliminated
  reward: Back in the fight
objective: Have the most eliminations when time ends.
win_condition: Most eliminations at the end of the match.
lose_condition: Anyone else has more.
fail_states:
- Being focused by several players
mechanics:
- Random spawns
- Health on elimination
building: 'off'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
camera: third_person
in_session_progression: Leaderboard position during the match.
persistent_progression: Elimination stats and level.
currencies:
- XP
unlocks:
- Weapon wraps
leaderboard: persistent
earn_sources:
- Eliminations
- Match wins
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Player Spawner
- Elimination Manager
- Score Manager
- Item Granter
- Timer
verse_systems:
- Health refill on elimination
- Spawn point picker away from enemies
scene_graph: false
map_scale: arena
memory_notes: Small arena; cheap.
audience: Teens and adults who play PvP shooters
difficulty: moderate
session_goal: quick
retention_hooks:
- Personal best scores
- Rank
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Every player for themselves in a compact arena. The score board is the only thing that matters.

## The loop, minute by minute

- **0:00-7:00**: Constant fights; leaders change often.
- **7:00-8:00**: A final scramble for the top spot.

## What makes it fun

- Simple to understand.
- Every elimination counts.

## Out of scope

- Teams
- Objectives
