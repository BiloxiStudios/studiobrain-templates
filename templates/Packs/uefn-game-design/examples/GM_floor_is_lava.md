---
template_version: '1.0'
template_category: entity
id: floor_is_lava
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
name: Floor Is Lava
family: social_and_party
mode: floor_is_lava
tagline: The lava rises. Get higher.
inspired_by:
- The Floor Is Lava (Roblox)
- Lava rise islands (UEFN)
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
round_count: 5
round_minutes: 1.5
respawn: none
end_of_round: Survivors score.
core_loop:
- action: Climb to safety
  reward: Height
- action: Lava rises
  reward: Pressure
- action: Survive
  reward: Points
objective: Survive each round.
win_condition: Most points.
lose_condition: Fewest.
fail_states:
- Lava
mechanics:
- Rising hazard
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
- Damage Volume
- Prop Mover
- Round Settings
verse_systems:
- Lava rise speed
scene_graph: false
map_scale: small
memory_notes: Cheap.
audience: All ages; friend groups and parties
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

The childhood game with a real rising floor.

## The loop, minute by minute

- **0:00-8:00**: Rounds.

## What makes it fun

- Panic.

## Out of scope

- Combat
