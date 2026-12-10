---
template_version: '1.0'
template_category: entity
id: obby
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
name: Obby
family: movement
mode: obby
tagline: Jump, dodge, reach the end.
inspired_by:
- Obby games (Roblox)
- Parkour islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 24
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 15
round_count: null
round_minutes: null
respawn: instant
end_of_round: Reaching the end gives a badge and a restart option.
core_loop:
- action: Clear a stage of jumps and hazards
  reward: A checkpoint
- action: Collect coins along the way
  reward: Coins
- action: Reach the final stage
  reward: A completion badge
objective: Finish every stage.
win_condition: You reach the final checkpoint.
lose_condition: No hard loss; falling sends you back to the last checkpoint.
fail_states:
- Falling
- Touching a hazard
mechanics:
- Checkpoints
- Moving platforms
- Kill bricks
building: 'off'
combat: none
movement:
- run
- jump
- sprint
camera: third_person
in_session_progression: Stage reached.
persistent_progression: Saved stage, coins and badges.
currencies:
- Coins
unlocks:
- Trails
- Skins
leaderboard: persistent
earn_sources:
- Stages
- Hidden coins
spend_sinks:
- Trails and skins
paid_offers: cosmetic
uefn_devices:
- Player Checkpoint
- Damage Volume
- Prop Mover
- Collectible Object
- Teleporter
- HUD Message
verse_systems:
- Saved stage (persistable weak_map)
- Skip stage offer
scene_graph: false
map_scale: medium
memory_notes: Many simple props; reuse meshes.
audience: All ages; players who like platforming and beating times
difficulty: casual
session_goal: medium
retention_hooks:
- Saved progress
- Hidden coins
- Skips
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A run of numbered stages, each a short jumping puzzle. Progress saves so you can return.

## The loop, minute by minute

- **0:00-15:00**: Stage after stage with checkpoints.

## What makes it fun

- Small wins every stage.
- Easy to understand.

## Out of scope

- Combat
