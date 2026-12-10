---
template_version: '1.0'
template_category: entity
id: tycoon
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
name: Tycoon
family: tycoon_and_simulator
mode: tycoon
tagline: Buy a dropper. Earn. Buy more. Build an empire.
inspired_by:
- Star Wars Droid Tycoon (UEFN)
- Tycoon islands (UEFN)
- Restaurant and miner tycoons (Roblox)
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
- action: Claim an empty plot
  reward: A base
- action: Buy money makers with starting cash
  reward: Income
- action: Collect income and buy upgrades
  reward: A bigger base and more income
- action: Rebirth for a multiplier
  reward: Faster progress
objective: Complete your base.
win_condition: Every purchase on the plot bought.
lose_condition: No hard loss; progress only grows.
fail_states:
- None
mechanics:
- Plot claim
- Purchase buttons
- Income collector
- Rebirth
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Base grows piece by piece.
persistent_progression: Base, cash and rebirth level saved.
currencies:
- Cash
- Rebirth tokens
unlocks:
- Base sections
- Decorations
leaderboard: persistent
earn_sources:
- Passive income
- Collecting drops
spend_sinks:
- Base items
- Upgrades
paid_offers: convenience
uefn_devices:
- Button
- Conditional Button
- Prop Mover
- HUD Message
- Player Reference
- Vending Machine
verse_systems:
- Plot ownership
- Persisted purchases (persistable weak_map)
- Income tick
- Rebirth multiplier
scene_graph: false
map_scale: medium
memory_notes: Each plot spawns its own props; budget per plot times plot count.
audience: Kids and teens; players who like steady progress
difficulty: casual
session_goal: long
retention_hooks:
- Offline earnings
- Rebirth
- Showing off a base
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Claim an empty plot and grow it into a money machine. Each purchase pays for the next.

## The loop, minute by minute

- **0:00-5:00**: First droppers and conveyors.
- **5:00-30:00**: Upgrades, new floors and a rebirth.

## What makes it fun

- Steady visible growth.
- Numbers go up.

## Out of scope

- PvP raiding
