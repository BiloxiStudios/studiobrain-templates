---
template_version: '1.0'
template_category: entity
id: king_of_the_hill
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
name: King Of The Hill
family: competitive_shooter
mode: king_of_the_hill
tagline: Stand on the hill. Push everyone else off.
inspired_by:
- King of the hill islands (UEFN)
- KOTH modes (Roblox)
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
end_of_round: The player with the most hill time wins.
core_loop:
- action: Run to the current hill
  reward: Position
- action: Stand inside alone
  reward: Points every second
- action: The hill moves; follow it
  reward: A new fight
objective: Hold the hill longer than anyone.
win_condition: Most hill time.
lose_condition: Someone else holds it longer.
fail_states:
- Contested hill gives nobody points
mechanics:
- Moving capture zone
- Contest rule
building: 'off'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
camera: third_person
in_session_progression: Hill time.
persistent_progression: Wins.
currencies:
- XP
unlocks:
- Crowns
leaderboard: persistent
earn_sources:
- Hill time
- Wins
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Capture Area
- Score Manager
- Map Indicator
- Timer
- Player Spawner
verse_systems:
- Hill rotation
- Contest detection
scene_graph: false
map_scale: arena
memory_notes: Small; cheap.
audience: Teens and adults who play PvP shooters
difficulty: moderate
session_goal: quick
retention_hooks:
- Chaotic fights
- Short sessions
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

One hill, many players. Points only flow when you hold it alone, and it moves every minute.

## The loop, minute by minute

- **0:00-8:00**: Fights at each hill as it moves.

## What makes it fun

- Constant chaos at one spot.
- Clever flanks to steal the hill.

## Out of scope

- Teams
