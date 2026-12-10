---
template_version: '1.0'
template_category: entity
id: journey_survival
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
name: Journey Survival
family: survival_and_coop
mode: journey_survival
tagline: Keep moving. Scavenge. Reach the end of the road.
inspired_by:
- Dead Rails
- Road to Area 51 and 100 Miles Down the River (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 6
team_structure: co_op
team_count: null
join_in_progress: true
session_minutes: 30
round_count: 1
round_minutes: 30
respawn: none
end_of_round: Reaching the end or the whole team falling.
core_loop:
- action: Drive or float the vehicle forward
  reward: Distance
- action: Stop to scavenge towns
  reward: Fuel and gear
- action: Fight off threats
  reward: Survival
objective: Reach the destination.
win_condition: Destination reached.
lose_condition: Team dies or vehicle stops for good.
fail_states:
- Out of fuel
mechanics:
- Moving vehicle base
- Scavenging
- Fuel
building: 'off'
combat: mixed
movement:
- run
- jump
- sprint
- slide
camera: third_person
in_session_progression: Distance.
persistent_progression: Classes.
currencies:
- Bonds
unlocks:
- Classes
leaderboard: persistent
earn_sources:
- Distance
spend_sinks:
- Classes
paid_offers: cosmetic
uefn_devices:
- Vehicle Spawner
- Creature Spawner
- Item Spawner
- HUD Message
verse_systems:
- Procedural road segments
scene_graph: true
map_scale: open_world
memory_notes: Generate segments and unload behind.
audience: Teens and adults who like co-op against AI
difficulty: moderate
session_goal: medium
retention_hooks:
- Distance records
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A one-way trip with a vehicle as the base.

## The loop, minute by minute

- **0:00-30:00**: The journey.

## What makes it fun

- Road trip stories.

## Out of scope

- Free roam
