---
template_version: '1.0'
template_category: entity
id: racing
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- movement
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Racing
family: movement
mode: racing
tagline: Three laps. One winner.
inspired_by:
- Racing islands (UEFN)
- Racing games (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 2
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: false
session_minutes: 8
round_count: 3
round_minutes: 2.5
respawn: instant
end_of_round: Points by finishing position.
core_loop:
- action: Pick a car
  reward: A vehicle
- action: Race laps through checkpoints
  reward: Position
- action: Finish
  reward: Points
objective: Finish first.
win_condition: Most points after all races.
lose_condition: No hard loss; falling sends you back to the last checkpoint.
fail_states:
- Off track
- Crash
mechanics:
- Checkpoints
- Laps
- Boost pads
building: 'off'
combat: none
movement:
- drive
- boost
- drift
camera: third_person
in_session_progression: Position.
persistent_progression: Cars and times.
currencies:
- Coins
unlocks:
- Trails
- Skins
leaderboard: persistent
earn_sources:
- Finishes
spend_sinks:
- Trails and skins
paid_offers: cosmetic
uefn_devices:
- Race Manager
- Race Checkpoint
- Vehicle Spawner
- Movement Modulator
- Timer
verse_systems:
- Points table
scene_graph: false
map_scale: medium
memory_notes: A track; moderate.
audience: All ages; players who like platforming and beating times
difficulty: moderate
session_goal: quick
retention_hooks:
- Car unlocks
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Classic lap racing with points across a short cup.

## The loop, minute by minute

- **0:00-8:00**: Three races.

## What makes it fun

- Close finishes.

## Out of scope

- Weapons
