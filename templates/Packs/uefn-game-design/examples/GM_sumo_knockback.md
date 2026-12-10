---
template_version: '1.0'
template_category: entity
id: sumo_knockback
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
name: Sumo Knockback
family: sports_and_physics
mode: sumo_knockback
tagline: Push them off. Stay on.
inspired_by:
- Knockback arenas (UEFN)
- Sumo games (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 2
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 8
round_count: 5
round_minutes: 1.5
respawn: none
end_of_round: Last on the platform.
core_loop:
- action: Hit with knockback
  reward: Distance
- action: Push players off
  reward: Points
- action: Stay on
  reward: The round
objective: Be last on.
win_condition: Most rounds.
lose_condition: Fewest.
fail_states:
- Fall
mechanics:
- Knockback
- Shrinking platform
building: 'off'
combat: melee
movement:
- run
- jump
- dive
camera: third_person
in_session_progression: Points.
persistent_progression: Wins.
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
- Damage Volume
- Prop Mover
- Round Settings
verse_systems:
- Knockback
scene_graph: false
map_scale: arena
memory_notes: Cheap.
audience: All ages; sports fans and friend groups
difficulty: casual
session_goal: quick
retention_hooks:
- Quick
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Push everyone else off a shrinking platform.

## The loop, minute by minute

- **0:00-8:00**: Rounds.

## What makes it fun

- Physics chaos.

## Out of scope

- Weapons
