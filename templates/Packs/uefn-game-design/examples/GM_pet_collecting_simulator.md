---
template_version: '1.0'
template_category: entity
id: pet_collecting_simulator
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
name: Pet Collecting Simulator
family: tycoon_and_simulator
mode: pet_collecting_simulator
tagline: Hatch eggs. Collect rare pets. Farm faster.
inspired_by:
- Pet Simulator 99 (Roblox)
- MONSTER COLLECTION (UEFN)
- Bee Swarm Simulator (Roblox)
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
end_of_round: No rounds; progress saves when the player leaves.
core_loop:
- action: Break coins and objects in zones
  reward: Currency
- action: Buy and hatch eggs
  reward: Pets of different rarity
- action: Equip pets to farm faster
  reward: More currency
- action: Unlock new zones
  reward: Better eggs
objective: Complete the pet index.
win_condition: Every pet collected.
lose_condition: No hard loss; progress only grows.
fail_states:
- None
mechanics:
- Eggs and rarities
- Equipped pet slots
- Zones
- Trading
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Equipped pet power.
persistent_progression: Pet inventory and index.
currencies:
- Coins
- Diamonds
unlocks:
- Zones
- Pet slots
leaderboard: persistent
earn_sources:
- Breakables
- Quests
spend_sinks:
- Eggs
- Upgrades
paid_offers: convenience
uefn_devices:
- Collectible Object
- Vending Machine
- Teleporter
- HUD Message
- Barrier
verse_systems:
- Weighted rarity rolls
- Pet follow AI
- Inventory save
scene_graph: true
map_scale: large
memory_notes: Pets follow each player; cap equipped pets visible to others.
audience: Kids and teens; players who like steady progress
difficulty: casual
session_goal: long
retention_hooks:
- Rare pets
- Index completion
- Events
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Hatch eggs, collect pets of rising rarity and use them to farm the next zone.

## The loop, minute by minute

- **0:00-30:00**: Farm, hatch, unlock.

## What makes it fun

- Rare drops.
- Collection.

## Out of scope

- Real-money random items for minors
