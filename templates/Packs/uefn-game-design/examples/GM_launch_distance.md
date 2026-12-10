---
template_version: '1.0'
template_category: entity
id: launch_distance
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
name: Launch And Climb Simulator
family: tycoon_and_simulator
mode: launch_distance
tagline: Go further. Upgrade. Go further again.
inspired_by:
- GO UP FOR BRAINROTS (UEFN)
- Throw An Egg Into Space and Grow Wings! (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 24
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 20
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; progress saves when the player leaves.
core_loop:
- action: Launch, throw or fly
  reward: Distance or height
- action: Collect money based on distance
  reward: Coins
- action: Upgrade power and gear
  reward: A longer next launch
objective: Reach the furthest zone.
win_condition: Final zone reached.
lose_condition: No hard loss; progress only grows.
fail_states:
- Short launches
mechanics:
- Distance reward
- Upgrades
- Zones by distance
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Distance.
persistent_progression: Upgrades.
currencies:
- Coins
unlocks:
- Zones
- Gear
leaderboard: persistent
earn_sources:
- Distance
spend_sinks:
- Upgrades
paid_offers: convenience
uefn_devices:
- Launch Pad
- Movement Modulator
- HUD Message
- Vending Machine
verse_systems:
- Distance tracking
- Upgrade curve
scene_graph: false
map_scale: large
memory_notes: Long sight lines; use simple distant props.
audience: Kids and teens; players who like steady progress
difficulty: casual
session_goal: long
retention_hooks:
- Record distances
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A one-button loop of launching further every time and spending the reward on more power.

## The loop, minute by minute

- **0:00-20:00**: Launch and upgrade.

## What makes it fun

- Watching yourself fly further.

## Out of scope

- Combat
