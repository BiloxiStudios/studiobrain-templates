---
template_version: '1.0'
template_category: entity
id: night_survival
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
name: Night Survival
family: survival_and_coop
mode: night_survival
tagline: Keep the fire lit. Survive the nights.
inspired_by:
- 99 Nights in the Forest (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 5
team_structure: co_op
team_count: null
join_in_progress: true
session_minutes: 40
round_count: 99
round_minutes: 0.5
respawn: none
end_of_round: Each night survived counts; dawn brings safety.
core_loop:
- action: Gather fuel by day
  reward: Wood
- action: Feed the campfire
  reward: Light radius
- action: Survive the night monster
  reward: Day count
- action: Rescue lost characters
  reward: Rewards
objective: Survive as many nights as possible.
win_condition: Survive the target night.
lose_condition: Everyone dies.
fail_states:
- Fire goes out
- Caught in the dark
mechanics:
- Day night cycle
- Campfire light radius
- Classes
building: 'off'
combat: mixed
movement:
- run
- jump
- sprint
- slide
camera: third_person
in_session_progression: Night count.
persistent_progression: Classes and badges.
currencies:
- Diamonds
unlocks:
- Classes
leaderboard: persistent
earn_sources:
- Nights survived
spend_sinks:
- Classes
paid_offers: cosmetic
uefn_devices:
- Day Sequence
- Creature Spawner
- Item Spawner
- HUD Message
verse_systems:
- Light radius safety
- Night monster AI
scene_graph: true
map_scale: large
memory_notes: Forest density; use HLODs.
audience: Teens and adults who like co-op against AI
difficulty: moderate
session_goal: long
retention_hooks:
- Night records
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A cosy-scary co-op. Gather by day, defend the fire at night.

## The loop, minute by minute

- **0:00-40:00**: Day and night cycles.

## What makes it fun

- Tension at dusk.

## Out of scope

- PvP
