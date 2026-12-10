---
template_version: '1.0'
template_category: entity
id: dropper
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
name: Dropper
family: movement
mode: dropper
tagline: Fall. Dodge. Land in the water.
inspired_by:
- Dropper maps (UEFN
- Minecraft)
- Dropper obbies (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 16
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 10
round_count: null
round_minutes: null
respawn: instant
end_of_round: Each level ends with a safe landing.
core_loop:
- action: Jump into a shaft
  reward: A fall
- action: Steer around obstacles
  reward: Survival
- action: Land in the safe zone
  reward: The next level
objective: Clear every level.
win_condition: Last level cleared.
lose_condition: No hard loss; falling sends you back to the last checkpoint.
fail_states:
- Hitting an obstacle
mechanics:
- Freefall steering
- Safe landing zones
building: 'off'
combat: none
movement:
- freefall steering
camera: third_person
in_session_progression: Level.
persistent_progression: Levels cleared.
currencies:
- Coins
unlocks:
- Trails
- Skins
leaderboard: persistent
earn_sources:
- Levels
spend_sinks:
- Trails and skins
paid_offers: cosmetic
uefn_devices:
- Damage Volume
- Water Volume
- Teleporter
- Player Checkpoint
verse_systems:
- Level select
scene_graph: false
map_scale: small
memory_notes: Small shafts; cheap.
audience: All ages; players who like platforming and beating times
difficulty: moderate
session_goal: quick
retention_hooks:
- Short levels
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Short levels where players fall down a shaft and steer around obstacles to a safe landing.

## The loop, minute by minute

- **0:00-10:00**: Level after level.

## What makes it fun

- Fast and visual.

## Out of scope

- Climbing
