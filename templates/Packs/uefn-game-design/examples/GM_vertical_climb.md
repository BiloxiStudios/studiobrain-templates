---
template_version: '1.0'
template_category: entity
id: vertical_climb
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
name: Vertical Climb
family: movement
mode: vertical_climb
tagline: Only up. Don't look down.
inspired_by:
- Only Up style islands (UEFN)
- Tower of Hell (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 24
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 30
round_count: null
round_minutes: null
respawn: instant
end_of_round: Height record saved.
core_loop:
- action: Climb a tall chain of floating objects
  reward: Height
- action: Fall and lose height
  reward: Tension
- action: Reach a new record height
  reward: A record
objective: Reach the top.
win_condition: Reach the top.
lose_condition: No hard loss; falling sends you back to the last checkpoint.
fail_states:
- Falling a long way
mechanics:
- No checkpoints or few checkpoints
- Height meter
building: 'off'
combat: none
movement:
- run
- jump
- sprint
camera: third_person
in_session_progression: Height.
persistent_progression: Best height.
currencies:
- Coins
unlocks:
- Trails
- Skins
leaderboard: persistent
earn_sources:
- Height milestones
spend_sinks:
- Trails and skins
paid_offers: cosmetic
uefn_devices:
- HUD Message
- Accolades
- Player Checkpoint
verse_systems:
- Height tracker
scene_graph: false
map_scale: medium
memory_notes: A tall stack of props; stream by height if needed.
audience: All ages; players who like platforming and beating times
difficulty: hard
session_goal: long
retention_hooks:
- Records
- Streamable fails
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A huge vertical climb with few or no checkpoints. One slip can cost minutes.

## The loop, minute by minute

- **0:00-30:00**: A long climb.

## What makes it fun

- High stakes jumps.

## Out of scope

- Respawn at height
