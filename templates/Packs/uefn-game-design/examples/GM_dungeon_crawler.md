---
template_version: '1.0'
template_category: entity
id: dungeon_crawler
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- survival_and_coop
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Dungeon Crawler
family: survival_and_coop
mode: dungeon_crawler
tagline: Clear the rooms. Grab the loot. Find the boss.
inspired_by:
- Dungeon Quest (Roblox)
- Dungeon islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 4
team_structure: co_op
team_count: null
join_in_progress: true
session_minutes: 25
round_count: 1
round_minutes: 25
respawn: timed
end_of_round: Boss defeated; loot screen.
core_loop:
- action: Enter a room
  reward: Enemies
- action: Clear it
  reward: Loot
- action: Reach the boss
  reward: A big reward
objective: Defeat the boss.
win_condition: Boss defeated.
lose_condition: Team wiped.
fail_states:
- Traps
mechanics:
- Rooms
- Loot rarity
- Gear
building: 'off'
combat: mixed
movement:
- run
- jump
- sprint
- slide
camera: third_person
in_session_progression: Gear.
persistent_progression: Gear and level.
currencies:
- Gold
unlocks:
- Dungeons
leaderboard: persistent
earn_sources:
- Loot
spend_sinks:
- Gear
paid_offers: cosmetic
uefn_devices:
- Guard Spawner
- Item Spawner
- Barrier
- Teleporter
- Lock
verse_systems:
- Room clear gates
- Loot tables
scene_graph: false
map_scale: medium
memory_notes: Room by room; stream.
audience: Teens and adults who like co-op against AI
difficulty: moderate
session_goal: medium
retention_hooks:
- Loot
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Rooms of enemies leading to a boss, with gear that carries over.

## The loop, minute by minute

- **0:00-25:00**: Rooms and a boss.

## What makes it fun

- Loot.

## Out of scope

- Open world
