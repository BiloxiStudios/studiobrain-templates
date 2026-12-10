---
template_version: '1.0'
template_category: entity
id: restaurant_management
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
name: Restaurant Management
family: tycoon_and_simulator
mode: restaurant_management
tagline: Take orders. Cook. Keep customers happy.
inspired_by:
- Restaurant tycoons (Roblox)
- Cafe islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 8
team_structure: co_op
team_count: null
join_in_progress: true
session_minutes: 20
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; progress saves when the player leaves.
core_loop:
- action: Take customer orders
  reward: Tickets
- action: Cook and serve dishes
  reward: Tips and money
- action: Upgrade kitchen and dining room
  reward: More customers
objective: Grow a five star restaurant.
win_condition: Top rating.
lose_condition: No hard loss; progress only grows.
fail_states:
- Customers leave unhappy
mechanics:
- Orders
- Cooking stations
- Rating
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Rating.
persistent_progression: Restaurant upgrades.
currencies:
- Cash
unlocks:
- Recipes
- Decor
leaderboard: persistent
earn_sources:
- Orders
- Tips
spend_sinks:
- Stations
- Decor
paid_offers: convenience
uefn_devices:
- Button
- Item Granter
- NPC Spawner
- HUD Message
- Timer
verse_systems:
- Order queue
- Customer patience
- Persisted upgrades
scene_graph: false
map_scale: small
memory_notes: NPC customers; cap count.
audience: Kids and teens; players who like steady progress
difficulty: casual
session_goal: long
retention_hooks:
- Decorating
- Co-op shifts
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Run a busy kitchen alone or with friends. Serve fast to earn upgrades.

## The loop, minute by minute

- **0:00-20:00**: Shifts and upgrades.

## What makes it fun

- Busy rush moments.

## Out of scope

- Combat
