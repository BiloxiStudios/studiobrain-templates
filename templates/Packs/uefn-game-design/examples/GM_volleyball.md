---
template_version: '1.0'
template_category: entity
id: volleyball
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
name: Volleyball
family: sports_and_physics
mode: volleyball
tagline: Bump. Set. Spike.
inspired_by:
- Volleyball Legends (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 2
players_max: 12
team_structure: two_teams
team_count: 2
join_in_progress: true
session_minutes: 10
round_count: 3
round_minutes: 3
respawn: instant
end_of_round: Best of three sets.
core_loop:
- action: Receive the serve
  reward: A rally
- action: Set and spike
  reward: Points
- action: Win sets
  reward: The match
objective: Win two sets.
win_condition: Two sets.
lose_condition: Opponent wins two.
fail_states:
- Ball touches your court
mechanics:
- Timing hits
- Character styles
building: 'off'
combat: none
movement:
- run
- jump
- dive
camera: third_person
in_session_progression: Points.
persistent_progression: Styles.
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
- Ball Spawner
- Score Manager
- Trigger
- Team Settings & Inventory
verse_systems:
- Hit timing
- Ball arc
scene_graph: false
map_scale: arena
memory_notes: Cheap.
audience: All ages; sports fans and friend groups
difficulty: moderate
session_goal: quick
retention_hooks:
- Styles
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A timing-heavy volleyball game with special play styles.

## The loop, minute by minute

- **0:00-10:00**: Sets.

## What makes it fun

- Spikes.

## Out of scope

- Full rule set
