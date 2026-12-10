---
template_version: '1.0'
template_category: entity
id: mining_simulator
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
name: Mining Simulator
family: tycoon_and_simulator
mode: mining_simulator
tagline: Dig deeper. Find rarer ore.
inspired_by:
- Mining simulators (Roblox)
- Mining islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 16
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 25
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; progress saves when the player leaves.
core_loop:
- action: Mine blocks with a tool
  reward: Ore
- action: Sell ore when the backpack is full
  reward: Coins
- action: Upgrade tool and backpack
  reward: Deeper mining
objective: Reach the deepest layer.
win_condition: Bottom layer reached.
lose_condition: No hard loss; progress only grows.
fail_states:
- Full backpack
mechanics:
- Destructible blocks
- Backpack capacity
- Depth layers
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Depth.
persistent_progression: Tools and coins.
currencies:
- Coins
unlocks:
- Tools
- Layers
leaderboard: persistent
earn_sources:
- Selling ore
spend_sinks:
- Tools
- Backpacks
paid_offers: convenience
uefn_devices:
- Vending Machine
- Teleporter
- HUD Message
verse_systems:
- Block grid and regeneration
- Ore rarity by depth
scene_graph: true
map_scale: medium
memory_notes: Block counts; regenerate in chunks.
audience: Kids and teens; players who like steady progress
difficulty: casual
session_goal: long
retention_hooks:
- Rare ore
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Dig down through layers of blocks. Deeper layers hold rarer ore.

## The loop, minute by minute

- **0:00-25:00**: Dig, sell, upgrade.

## What makes it fun

- Discovery.

## Out of scope

- PvP
