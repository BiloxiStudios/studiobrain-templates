---
template_version: '1.0'
template_category: entity
id: ball_sports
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
name: Football (Soccer)
family: sports_and_physics
mode: ball_sports
tagline: Pass. Shoot. Score.
inspired_by:
- Ragdoll Soccer and Illegal Soccer (Roblox)
- Soccer islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 2
players_max: 22
team_structure: two_teams
team_count: 2
join_in_progress: true
session_minutes: 10
round_count: 2
round_minutes: 5
respawn: instant
end_of_round: Most goals after two halves.
core_loop:
- action: Win the ball
  reward: Possession
- action: Pass and shoot
  reward: Goals
- action: Defend
  reward: Clean sheet
objective: Score more goals.
win_condition: More goals.
lose_condition: Fewer goals.
fail_states:
- Fouls
mechanics:
- Ball physics
- Kick power
- Positions
building: 'off'
combat: none
movement:
- run
- jump
- dive
camera: third_person
in_session_progression: Score.
persistent_progression: Stats.
currencies:
- Coins
unlocks:
- Skins
- Celebrations
leaderboard: persistent
earn_sources:
- Goals
- Wins
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Ball Spawner
- Capture Area
- Score Manager
- Timer
- Team Settings & Inventory
verse_systems:
- Kick input
- Goal detection
scene_graph: false
map_scale: arena
memory_notes: Cheap.
audience: All ages; sports fans and friend groups
difficulty: moderate
session_goal: quick
retention_hooks:
- Skill moves
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Arcade football with simple controls and physics-driven fun.

## The loop, minute by minute

- **0:00-10:00**: Two halves.

## What makes it fun

- Team play.

## Out of scope

- Licensed leagues
