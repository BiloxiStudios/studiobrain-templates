---
template_version: '1.0'
template_category: entity
id: asymmetric_horror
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
name: Asymmetric Horror
family: puzzle_and_horror
mode: asymmetric_horror
tagline: One killer. Many survivors. Fix the generators.
inspired_by:
- Forsaken and Dandy's World (Roblox)
- Asymmetric horror islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 8
team_structure: one_versus_many
team_count: 2
join_in_progress: false
session_minutes: 15
round_count: 1
round_minutes: 12
respawn: none
end_of_round: Survivors escape or the killer wins.
core_loop:
- action: Survivors complete objectives
  reward: Exit power
- action: The killer hunts with abilities
  reward: Eliminations
- action: Escape or catch everyone
  reward: The round
objective: Escape, or catch every survivor.
win_condition: Your side's goal.
lose_condition: The other side's goal.
fail_states:
- Caught
mechanics:
- Asymmetric roles
- Character abilities
- Objectives
building: 'off'
combat: abilities
movement:
- walk
- run
- crouch
camera: third_person
in_session_progression: Objectives done.
persistent_progression: Characters.
currencies:
- Coins
unlocks:
- Characters
- Skins
leaderboard: persistent
earn_sources:
- Rounds
spend_sinks:
- Characters
paid_offers: cosmetic
uefn_devices:
- Class Designer
- Team Settings & Inventory
- Capture Area
- Elimination Manager
- Timer
verse_systems:
- Killer abilities
- Objective tracker
scene_graph: false
map_scale: medium
memory_notes: Characters.
audience: Teens who like scares
difficulty: hard
session_goal: medium
retention_hooks:
- Characters
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

One player hunts, the rest work together to escape.

## The loop, minute by minute

- **0:00-15:00**: The round.

## What makes it fun

- Asymmetry.

## Out of scope

- Gore
