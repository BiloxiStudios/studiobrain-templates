---
template_version: '1.0'
template_category: entity
id: job_simulator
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
name: Job Simulator
family: tycoon_and_simulator
mode: job_simulator
tagline: Clock in. Do the job well. Get promoted.
inspired_by:
- Patrol Sim (Roblox)
- Job simulators (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 24
team_structure: co_op
team_count: null
join_in_progress: true
session_minutes: 25
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; progress saves when the player leaves.
core_loop:
- action: Take a task from the job board
  reward: A task
- action: Complete it well
  reward: Pay and rating
- action: Get promoted
  reward: Better tasks and gear
objective: Reach the top rank.
win_condition: Highest rank.
lose_condition: No hard loss; progress only grows.
fail_states:
- Failed tasks
mechanics:
- Task board
- Rank
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Shift pay.
persistent_progression: Rank and gear.
currencies:
- Pay
unlocks:
- Vehicles
- Uniforms
leaderboard: persistent
earn_sources:
- Tasks
spend_sinks:
- Gear
paid_offers: convenience
uefn_devices:
- Tracker
- Vehicle Spawner
- NPC Spawner
- HUD Message
- Map Indicator
verse_systems:
- Task generator
- Rank save
scene_graph: false
map_scale: large
memory_notes: NPCs and vehicles; cap counts.
audience: Kids and teens; players who like steady progress
difficulty: casual
session_goal: long
retention_hooks:
- Promotions
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A satisfying everyday job turned into a ranked career.

## The loop, minute by minute

- **0:00-25:00**: Tasks and promotion.

## What makes it fun

- Competence.

## Out of scope

- Real violence
