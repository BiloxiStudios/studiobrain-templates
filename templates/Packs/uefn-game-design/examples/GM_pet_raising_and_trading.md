---
template_version: '1.0'
template_category: entity
id: pet_raising_and_trading
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- roleplay_and_world
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Pet Raising And Trading
family: roleplay_and_world
mode: pet_raising_and_trading
tagline: Hatch. Raise. Trade for a legendary.
inspired_by:
- Adopt Me! (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 32
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 40
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; free play.
core_loop:
- action: Care for a baby or pet's needs
  reward: Money and pet age
- action: Hatch eggs
  reward: New pets
- action: Trade pets with others
  reward: Rarer pets
objective: Raise and trade for the pets you want.
win_condition: Player goals such as a full-grown legendary.
lose_condition: No loss.
fail_states:
- None
mechanics:
- Needs
- Aging
- Trading
- Houses
building: 'off'
combat: none
movement:
- run
- jump
- drive
camera: third_person
in_session_progression: Pet age.
persistent_progression: Pets and house.
currencies:
- Bucks
unlocks:
- Pets
- Furniture
leaderboard: none
earn_sources:
- Care tasks
- Daily rewards
spend_sinks:
- Eggs
- Furniture
paid_offers: content
uefn_devices:
- Popup Dialog
- HUD Message
- Vending Machine
- Teleporter
verse_systems:
- Needs timers
- Secure trade UI
- Persisted inventory
scene_graph: true
map_scale: large
memory_notes: Pets and furniture; cap visible.
audience: Kids and teens who like social play and dress-up
difficulty: casual
session_goal: long
retention_hooks:
- Limited pets
- Trading
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A cosy pet game whose real engine is trading.

## The loop, minute by minute

- **0:00-40:00**: Care, hatch, trade.

## What makes it fun

- Collection.
- Social trading.

## Out of scope

- Unregulated trades for real money
