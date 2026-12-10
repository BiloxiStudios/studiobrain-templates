---
template_version: '1.0'
template_category: entity
id: piece_control
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- build_and_practice
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Piece Control
family: build_and_practice
mode: piece_control
tagline: Take their pieces. Trap them.
inspired_by:
- Piece Control 1v1 and 2v2 (UEFN)
platforms:
- uefn
is_primary: false
players_min: 2
players_max: 4
team_structure: two_teams
team_count: 2
join_in_progress: true
session_minutes: 10
round_count: 15
round_minutes: 0.7
respawn: none
end_of_round: Builds reset.
core_loop:
- action: Start in close quarters
  reward: A scenario
- action: Claim the opponent's build pieces
  reward: Control
- action: Trap and eliminate them
  reward: The round
objective: Win rounds by controlling builds.
win_condition: Round target reached.
lose_condition: Opponent reaches it.
fail_states:
- Losing your pieces
mechanics:
- Close build fights
- Round reset
building: 'on'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
- build ramps and walls
camera: third_person
in_session_progression: Round score.
persistent_progression: Wins.
currencies:
- XP
unlocks:
- Custom weapon loadouts
- Map variants
leaderboard: persistent
earn_sources:
- Round wins
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Round Settings
- Item Granter
- Barrier
- Elimination Manager
verse_systems:
- Build reset
scene_graph: false
map_scale: arena
memory_notes: Tiny; cheap.
audience: Fortnite players who build and want to improve
difficulty: expert
session_goal: quick
retention_hooks:
- Ranked practice
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Advanced close-range building practice in 1v1 or 2v2.

## The loop, minute by minute

- **0:00-10:00**: Short rounds.

## What makes it fun

- High skill ceiling.

## Out of scope

- Loot
