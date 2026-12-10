---
template_version: '1.0'
template_category: entity
id: golf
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
name: Mini Golf
family: sports_and_physics
mode: golf
tagline: Nine holes. Fewest strokes.
inspired_by:
- Mini golf islands (UEFN)
- Super Golf (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 8
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 15
round_count: 9
round_minutes: 1.5
respawn: none
end_of_round: Strokes added per hole.
core_loop:
- action: Aim and set power
  reward: A shot
- action: Sink the ball
  reward: Low strokes
- action: Move to the next hole
  reward: A new layout
objective: Fewest strokes.
win_condition: Lowest total.
lose_condition: Higher total.
fail_states:
- Out of bounds
mechanics:
- Aim and power
- Obstacles
building: 'off'
combat: none
movement:
- run
- jump
- dive
camera: third_person
in_session_progression: Strokes.
persistent_progression: Best rounds.
currencies:
- Coins
unlocks:
- Skins
- Celebrations
leaderboard: persistent
earn_sources:
- Rounds
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Ball Spawner
- Trigger
- Score Manager
- Teleporter
verse_systems:
- Aim UI
- Strokes
scene_graph: false
map_scale: medium
memory_notes: Cheap.
audience: All ages; sports fans and friend groups
difficulty: casual
session_goal: quick
retention_hooks:
- Courses
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A relaxed nine holes with silly obstacles.

## The loop, minute by minute

- **0:00-15:00**: Nine holes.

## What makes it fun

- Trick shots.

## Out of scope

- Realistic physics
