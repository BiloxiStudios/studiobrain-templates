---
template_version: '1.0'
template_category: entity
id: incremental
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- tycoon_and_simulator
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Incremental Game
family: tycoon_and_simulator
mode: incremental
tagline: Numbers on numbers on numbers.
inspired_by:
- Incremental and idle games (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 16
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 30
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; progress saves when the player leaves.
core_loop:
- action: Earn a resource
  reward: Resource
- action: Buy upgrades that grow production
  reward: Faster growth
- action: Prestige to unlock a new layer
  reward: Permanent bonus
objective: Reach the last prestige layer.
win_condition: All layers unlocked.
lose_condition: No hard loss; progress only grows.
fail_states:
- None
mechanics:
- Exponential upgrades
- Prestige layers
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Production rate.
persistent_progression: Prestige layers.
currencies:
- Points
- Prestige points
unlocks:
- Layers
leaderboard: persistent
earn_sources:
- Production
spend_sinks:
- Upgrades
paid_offers: convenience
uefn_devices:
- HUD Message
- Button
verse_systems:
- Big number maths
- Offline progress
scene_graph: false
map_scale: small
memory_notes: Light.
audience: Kids and teens; players who like steady progress
difficulty: casual
session_goal: long
retention_hooks:
- Offline gains
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A pure numbers game with prestige layers that reshape the run.

## The loop, minute by minute

- **0:00-30:00**: Upgrades and prestige.

## What makes it fun

- Exponential growth.

## Out of scope

- Action
