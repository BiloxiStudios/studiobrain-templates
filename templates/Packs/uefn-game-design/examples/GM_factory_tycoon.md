---
template_version: '1.0'
template_category: entity
id: factory_tycoon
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
name: Factory Tycoon
family: tycoon_and_simulator
mode: factory_tycoon
tagline: Build the line. Optimise the factory.
inspired_by:
- Factory tycoons (Roblox)
- Build an AI and Build a Bakery (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 8
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 40
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; progress saves when the player leaves.
core_loop:
- action: Place machines and conveyors
  reward: A production line
- action: Feed raw material in
  reward: Products
- action: Sell products and upgrade machines
  reward: Higher output
objective: Reach the top production tier.
win_condition: Final factory tier unlocked.
lose_condition: No hard loss; progress only grows.
fail_states:
- Bottlenecks
mechanics:
- Machine placement
- Conveyors
- Production chains
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Output per minute.
persistent_progression: Factory layout and money.
currencies:
- Cash
unlocks:
- Machines
- Recipes
leaderboard: persistent
earn_sources:
- Sold products
spend_sinks:
- Machines
- Upgrades
paid_offers: convenience
uefn_devices:
- Prop Mover
- Button
- Vending Machine
- HUD Message
verse_systems:
- Grid placement
- Production simulation
- Persisted layout
scene_graph: true
map_scale: medium
memory_notes: Many moving items on belts; cap items on screen.
audience: Kids and teens; players who like steady progress
difficulty: moderate
session_goal: long
retention_hooks:
- Optimisation
- New recipes
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A tycoon about designing a production line rather than just buying buttons.

## The loop, minute by minute

- **0:00-40:00**: Build, sell, upgrade.

## What makes it fun

- Puzzle of efficiency.

## Out of scope

- Combat
