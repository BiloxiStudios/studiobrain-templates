---
template_version: '1.0'
template_category: entity
id: clicker_simulator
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
name: Clicker Simulator
family: tycoon_and_simulator
mode: clicker_simulator
tagline: Click. Multiply. Rebirth.
inspired_by:
- Clicker Simulator (Roblox)
- Clicker islands (UEFN)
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
- action: Click or tap
  reward: Clicks
- action: Buy multipliers and pets
  reward: More clicks per tap
- action: Rebirth
  reward: Permanent multiplier
objective: Reach the highest rebirth.
win_condition: Top rebirth tier.
lose_condition: No hard loss; progress only grows.
fail_states:
- None
mechanics:
- Tap input
- Multipliers
- Rebirth
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Clicks per tap.
persistent_progression: Rebirths and pets.
currencies:
- Clicks
- Gems
unlocks:
- Zones
- Pets
leaderboard: persistent
earn_sources:
- Taps
- Auto-clicker
spend_sinks:
- Multipliers
- Eggs
paid_offers: convenience
uefn_devices:
- Input Trigger
- HUD Message
- Vending Machine
- Teleporter
verse_systems:
- Number formatting for large values
- Rebirth math
- Persistence
scene_graph: false
map_scale: small
memory_notes: Light.
audience: Kids and teens; players who like steady progress
difficulty: casual
session_goal: long
retention_hooks:
- Numbers growing
- Pets
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

The simplest incremental loop. Tap to earn and spend on bigger multipliers.

## The loop, minute by minute

- **0:00-20:00**: Tap, buy, rebirth.

## What makes it fun

- Big numbers.

## Out of scope

- Skill challenges
