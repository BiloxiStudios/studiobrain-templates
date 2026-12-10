---
template_version: '1.0'
template_category: entity
id: grow_garden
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
name: Grow A Garden
family: tycoon_and_simulator
mode: grow_garden
tagline: Plant. Wait. Harvest. Sell.
inspired_by:
- GROW THE BRAINROT (UEFN)
- Grow a Garden (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 16
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 20
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; progress saves when the player leaves.
core_loop:
- action: Buy seeds from a shop that restocks
  reward: Seeds
- action: Plant and wait as they grow in real time
  reward: Crops
- action: Harvest and sell
  reward: Coins
- action: Buy rarer seeds and mutations
  reward: Higher value crops
objective: Grow the most valuable garden.
win_condition: Rarest crops grown.
lose_condition: No hard loss; progress only grows.
fail_states:
- None
mechanics:
- Real-time growth
- Shop restock timer
- Weather mutations
- Pets
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Garden value.
persistent_progression: Garden, coins and seeds.
currencies:
- Coins
unlocks:
- Seeds
- Gear
leaderboard: persistent
earn_sources:
- Selling crops
spend_sinks:
- Seeds
- Gear
- Pets
paid_offers: convenience
uefn_devices:
- Timer
- Vending Machine
- Button
- Day Sequence
- HUD Message
verse_systems:
- Plant growth timers saved across sessions
- Shop restock schedule
scene_graph: true
map_scale: medium
memory_notes: Many plant props; use instancing and growth stages.
audience: Kids and teens; players who like steady progress
difficulty: casual
session_goal: long
retention_hooks:
- Return later for grown crops
- Restock times
- Weather events
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A cosy idle loop. Plant seeds, come back to grown crops, sell and buy rarer seeds.

## The loop, minute by minute

- **0:00-20:00**: Plant, wait, harvest, check the shop.

## What makes it fun

- Coming back to a grown garden.
- Rare seed hunting.

## Out of scope

- Combat
