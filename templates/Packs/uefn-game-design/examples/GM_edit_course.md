---
template_version: '1.0'
template_category: entity
id: edit_course
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- build_and_practice
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Edit Course
family: build_and_practice
mode: edit_course
tagline: Edit fast. Beat your time.
inspired_by:
- Edit course islands (UEFN)
platforms:
- uefn
is_primary: false
players_min: 1
players_max: 16
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 10
round_count: null
round_minutes: null
respawn: instant
end_of_round: Your time is saved; restart any time.
core_loop:
- action: Start the timer at the course entrance
  reward: A run
- action: Edit each wall or ramp to pass through
  reward: Progress
- action: Finish the course
  reward: A time
objective: Finish the course quickly.
win_condition: A new personal best.
lose_condition: No loss; slower runs.
fail_states:
- Wrong edit costs time
mechanics:
- Edit challenges
- Timer
building: 'on'
combat: none
movement:
- sprint
- slide
- mantle
- jump
- build ramps and walls
camera: third_person
in_session_progression: Checkpoint progress.
persistent_progression: Best times per course.
currencies:
- XP
unlocks:
- Custom weapon loadouts
- Map variants
leaderboard: persistent
earn_sources:
- Course completions
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Race Checkpoint
- Race Manager
- Timer
- Player Spawner
verse_systems:
- Best time saved per player
scene_graph: false
map_scale: small
memory_notes: Small; cheap.
audience: Fortnite players who build and want to improve
difficulty: hard
session_goal: quick
retention_hooks:
- Personal bests
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A solo course of walls and pieces to edit through as fast as possible.

## The loop, minute by minute

- **0:00-10:00**: Repeated runs.

## What makes it fun

- Measurable improvement.

## Out of scope

- Combat
