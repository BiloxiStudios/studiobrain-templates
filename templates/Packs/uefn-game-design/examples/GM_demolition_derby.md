---
template_version: '1.0'
template_category: entity
id: demolition_derby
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
name: Demolition Derby
family: sports_and_physics
mode: demolition_derby
tagline: Last car running wins.
inspired_by:
- Derby islands (UEFN)
- Demolition derby (Roblox)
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
round_count: 3
round_minutes: 2.5
respawn: none
end_of_round: Last car running.
core_loop:
- action: Drive into other cars
  reward: Damage
- action: Avoid hits
  reward: Survival
- action: Be last running
  reward: The round
objective: Last car running.
win_condition: Most rounds.
lose_condition: Fewest.
fail_states:
- Car destroyed
mechanics:
- Car damage
building: 'off'
combat: mixed
movement:
- drive
- boost
camera: third_person
in_session_progression: Health.
persistent_progression: Cars.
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
- Vehicle Spawner
- Round Settings
- Elimination Manager
verse_systems:
- Last car detection
scene_graph: false
map_scale: arena
memory_notes: Vehicles.
audience: All ages; sports fans and friend groups
difficulty: moderate
session_goal: quick
retention_hooks:
- Cars
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Smash cars until one is left.

## The loop, minute by minute

- **0:00-8:00**: Rounds.

## What makes it fun

- Crashes.

## Out of scope

- Racing
