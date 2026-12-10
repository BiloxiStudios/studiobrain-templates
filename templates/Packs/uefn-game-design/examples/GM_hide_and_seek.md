---
template_version: '1.0'
template_category: entity
id: hide_and_seek
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- social_and_party
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Hide And Seek
family: social_and_party
mode: hide_and_seek
tagline: Hide. Count. Seek.
inspired_by:
- Hide and Seek Extreme (Roblox)
- Hide and seek islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 3
players_max: 16
team_structure: one_versus_many
team_count: 2
join_in_progress: false
session_minutes: 12
round_count: 4
round_minutes: 3
respawn: none
end_of_round: Seeker changes each round.
core_loop:
- action: Hide while the seeker counts
  reward: A hiding spot
- action: Seeker tags hiders
  reward: Points
- action: Survive the timer
  reward: Points for hiders
objective: Stay hidden or tag everyone.
win_condition: Most points.
lose_condition: Fewest points.
fail_states:
- Tagged
mechanics:
- Tag
- Seeker rotation
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Points.
persistent_progression: Wins.
currencies:
- Coins
unlocks:
- Emotes
- Skins
leaderboard: session
earn_sources:
- Rounds
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Team Settings & Inventory
- Timer
- Barrier
- Round Settings
verse_systems:
- Tag detection
- Seeker rotation
scene_graph: false
map_scale: medium
memory_notes: Cheap.
audience: All ages; friend groups and parties
difficulty: casual
session_goal: quick
retention_hooks:
- Group fun
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

The playground game in a big scaled-up house or town.

## The loop, minute by minute

- **0:00-12:00**: Rounds.

## What makes it fun

- Simple.
- Social.

## Out of scope

- Weapons
