---
template_version: '1.0'
template_category: entity
id: scrims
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
name: Scrims
family: build_and_practice
mode: scrims
tagline: Organised practice for teams and creators.
inspired_by:
- Scrim and tournament practice islands (UEFN)
platforms:
- uefn
is_primary: false
players_min: 8
players_max: 100
team_structure: squads
team_count: 25
join_in_progress: false
session_minutes: 25
round_count: 1
round_minutes: 25
respawn: none
end_of_round: Placement and eliminations are scored like a tournament.
core_loop:
- action: Join a code lobby with a team
  reward: A match slot
- action: Play a full battle royale
  reward: Placement points
- action: Review the scoreboard
  reward: Practice notes
objective: Score tournament points.
win_condition: Highest points across scrim games.
lose_condition: Lower points.
fail_states:
- Early elimination
mechanics:
- Tournament scoring
- Host controls
building: 'on'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
- build ramps and walls
camera: third_person
in_session_progression: Points.
persistent_progression: Scrim history.
currencies:
- XP
unlocks:
- Custom weapon loadouts
- Map variants
leaderboard: persistent
earn_sources:
- Placement
- Eliminations
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Storm Controller
- Player Spawner
- Item Spawner
- Elimination Manager
- Score Manager
- Round Settings
verse_systems:
- Points table
- Host controls
scene_graph: false
map_scale: large
memory_notes: Full battle royale map; plan budget like battle_royale.
audience: Fortnite players who build and want to improve
difficulty: expert
session_goal: medium
retention_hooks:
- Team practice
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A competitive practice lobby with tournament scoring and host controls.

## The loop, minute by minute

- **0:00-25:00**: A full match.

## What makes it fun

- Real competitive feel.

## Out of scope

- Casual players
