---
template_version: '1.0'
template_category: entity
id: maze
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
name: Maze
family: puzzle_and_horror
mode: maze
tagline: Find the way out.
inspired_by:
- Maze islands (UEFN)
- Mazes (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 8
team_structure: co_op
team_count: null
join_in_progress: false
session_minutes: 15
round_count: null
round_minutes: null
respawn: instant
end_of_round: Exit found.
core_loop:
- action: Explore the maze
  reward: Map knowledge
- action: Find keys
  reward: Doors
- action: Reach the exit
  reward: Time
objective: Exit.
win_condition: Exit found.
lose_condition: No loss.
fail_states:
- Lost
mechanics:
- Maze
- Keys
building: 'off'
combat: none
movement:
- walk
- run
- crouch
camera: third_person
in_session_progression: Keys.
persistent_progression: Times.
currencies: []
unlocks:
- Mazes
leaderboard: none
earn_sources:
- Exits
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- Lock
- Collectible Object
- Timer
verse_systems:
- Maze generator optional
scene_graph: false
map_scale: medium
memory_notes: Walls.
audience: Teens and adults who like puzzles or scares
difficulty: casual
session_goal: medium
retention_hooks:
- Times
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Simple maze exploration.

## The loop, minute by minute

- **0:00-15:00**: Maze.

## What makes it fun

- Exploration.

## Out of scope

- Combat
