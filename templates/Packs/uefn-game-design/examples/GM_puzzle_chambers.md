---
template_version: '1.0'
template_category: entity
id: puzzle_chambers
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
name: Puzzle Chambers
family: puzzle_and_horror
mode: puzzle_chambers
tagline: One chamber. One trick. Figure it out.
inspired_by:
- Puzzle islands (UEFN)
- Physics puzzles
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 2
team_structure: co_op
team_count: null
join_in_progress: false
session_minutes: 30
round_count: null
round_minutes: null
respawn: instant
end_of_round: Chamber solved.
core_loop:
- action: Enter a chamber
  reward: A puzzle
- action: Use buttons, boxes and switches
  reward: A solution
- action: Move on
  reward: A harder chamber
objective: Solve every chamber.
win_condition: Last chamber solved.
lose_condition: No loss.
fail_states:
- Stuck
mechanics:
- Buttons
- Pressure plates
- Movable objects
building: 'off'
combat: none
movement:
- walk
- run
- crouch
camera: first_person
in_session_progression: Chamber.
persistent_progression: Chambers solved.
currencies: []
unlocks:
- Chambers
leaderboard: none
earn_sources:
- Solves
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- Button
- Trigger
- Prop Mover
- Barrier
- Conditional Button
verse_systems:
- Puzzle logic
scene_graph: false
map_scale: small
memory_notes: Cheap.
audience: Teens and adults who like puzzles or scares
difficulty: moderate
session_goal: medium
retention_hooks:
- Clever solutions
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A sequence of small rooms each teaching and twisting one idea.

## The loop, minute by minute

- **0:00-30:00**: Chambers.

## What makes it fun

- Satisfying solutions.

## Out of scope

- Time pressure
