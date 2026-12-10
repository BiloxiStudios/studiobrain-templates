---
template_version: '1.0'
template_category: entity
id: horror_chase
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- puzzle_and_horror
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Horror Chase
family: puzzle_and_horror
mode: horror_chase
tagline: Find the exit. It is behind you.
inspired_by:
- Horror islands (UEFN)
- Doors and Rainbow Friends (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 4
team_structure: co_op
team_count: null
join_in_progress: false
session_minutes: 20
round_count: 1
round_minutes: 20
respawn: none
end_of_round: Escape or caught.
core_loop:
- action: Explore dark rooms
  reward: Keys and items
- action: Hide or run from the monster
  reward: Survival
- action: Reach the exit
  reward: Escape
objective: Escape.
win_condition: Escaped.
lose_condition: Caught.
fail_states:
- Caught
- Noise
mechanics:
- Monster AI
- Hiding spots
- Flashlight
building: 'off'
combat: none
movement:
- walk
- run
- crouch
camera: first_person
in_session_progression: Rooms reached.
persistent_progression: Escapes.
currencies: []
unlocks:
- Levels
leaderboard: none
earn_sources:
- Escapes
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- NPC Spawner
- Lock
- Trigger
- Audio Player
- Day Sequence
verse_systems:
- Monster AI
- Hiding
scene_graph: false
map_scale: medium
memory_notes: Lighting and fog.
audience: Teens who like scares
difficulty: moderate
session_goal: medium
retention_hooks:
- Scares
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Explore a dark place while something hunts you.

## The loop, minute by minute

- **0:00-20:00**: Explore and flee.

## What makes it fun

- Fear.

## Out of scope

- Gore
