---
template_version: '1.0'
template_category: entity
id: rocket_racing_track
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
name: Rocket Racing Track
family: movement
mode: rocket_racing_track
tagline: Drift, boost and fly through the track.
inspired_by:
- Rocket Racing tracks (UEFN)
platforms:
- uefn
is_primary: false
players_min: 1
players_max: 12
team_structure: free_for_all
team_count: null
join_in_progress: false
session_minutes: 6
round_count: 1
round_minutes: 3
respawn: instant
end_of_round: Finishing order.
core_loop:
- action: Drift to charge boost
  reward: Boost
- action: Use boost and flight sections
  reward: Speed
- action: Finish laps
  reward: A placement
objective: Win the race.
win_condition: First place.
lose_condition: No hard loss; falling sends you back to the last checkpoint.
fail_states:
- Falling off track
mechanics:
- Drift boost
- Flight
- Wall drive
building: 'off'
combat: none
movement:
- drive
- drift
- boost
- fly
- wall drive
camera: third_person
in_session_progression: Placement.
persistent_progression: Rank.
currencies:
- Coins
unlocks:
- Trails
- Skins
leaderboard: persistent
earn_sources:
- Placement
spend_sinks:
- Trails and skins
paid_offers: cosmetic
uefn_devices:
- Race Manager
- Race Checkpoint
- Rocket Racing track pieces
verse_systems:
- Track events
scene_graph: false
map_scale: medium
memory_notes: Track pieces; moderate.
audience: All ages; players who like platforming and beating times
difficulty: moderate
session_goal: quick
retention_hooks:
- Ranked
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A track built for Rocket Racing's arcade handling with flight and wall sections.

## The loop, minute by minute

- **0:00-6:00**: A race.

## What makes it fun

- Speed.

## Out of scope

- Custom cars
