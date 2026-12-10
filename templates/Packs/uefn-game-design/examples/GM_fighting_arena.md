---
template_version: '1.0'
template_category: entity
id: fighting_arena
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- sports_and_physics
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Fighting Arena
family: sports_and_physics
mode: fighting_arena
tagline: Combos and counters.
inspired_by:
- Fighting arenas (UEFN
- Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 2
players_max: 8
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 8
round_count: 5
round_minutes: 1
respawn: instant
end_of_round: Best of five.
core_loop:
- action: Pick a fighter
  reward: Moves
- action: Fight with combos and blocks
  reward: Damage
- action: Win rounds
  reward: The match
objective: Win three rounds.
win_condition: Three rounds.
lose_condition: Opponent wins three.
fail_states:
- Knocked out
mechanics:
- Combos
- Block
- Special moves
building: 'off'
combat: melee
movement:
- run
- jump
- dive
camera: third_person
in_session_progression: Rounds.
persistent_progression: Fighters.
currencies:
- Coins
unlocks:
- Skins
- Celebrations
leaderboard: persistent
earn_sources:
- Wins
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Class Designer
- Round Settings
- Elimination Manager
verse_systems:
- Combo input
- Hit stun
scene_graph: false
map_scale: arena
memory_notes: Cheap.
audience: All ages; sports fans and friend groups
difficulty: hard
session_goal: quick
retention_hooks:
- Mastery
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

One on one fights with a combo system.

## The loop, minute by minute

- **0:00-8:00**: Rounds.

## What makes it fun

- Execution.

## Out of scope

- Gore
