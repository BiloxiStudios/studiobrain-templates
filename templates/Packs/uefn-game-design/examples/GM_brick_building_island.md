---
template_version: '1.0'
template_category: entity
id: brick_building_island
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- creative_and_brand
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Brick Building Island
family: creative_and_brand
mode: brick_building_island
tagline: Snap bricks. Build a world.
inspired_by:
- LEGO islands in UEFN (brick mode)
platforms:
- uefn
is_primary: false
players_min: 1
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 40
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds.
core_loop:
- action: Collect brick sets
  reward: Pieces
- action: Build structures
  reward: Places
- action: Explore others' builds
  reward: Ideas
objective: Build.
win_condition: Player-made.
lose_condition: No loss.
fail_states:
- None
mechanics:
- Brick building
building: 'on'
combat: none
movement:
- run
- jump
- fly
camera: third_person
in_session_progression: Builds.
persistent_progression: Builds.
currencies: []
unlocks:
- Brick sets
leaderboard: none
earn_sources:
- Exploration
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- Brick building assets
- HUD Message
verse_systems:
- Build save
scene_graph: false
map_scale: medium
memory_notes: Brick pieces; cap.
audience: All ages; builders and visitors
difficulty: casual
session_goal: long
retention_hooks:
- Sets
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Brick building in UEFN. Brand assets need Epic's licensed kit and rules.

## The loop, minute by minute

- **0:00-40:00**: Building.

## What makes it fun

- Toy feel.

## Out of scope

- Unlicensed brand use
