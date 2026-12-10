---
template_version: '1.0'
template_category: entity
id: escape_room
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
name: Escape Room
family: puzzle_and_horror
mode: escape_room
tagline: Find the clues. Open the door.
inspired_by:
- Escape room islands (UEFN)
- Escape rooms (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 4
team_structure: co_op
team_count: null
join_in_progress: false
session_minutes: 25
round_count: 1
round_minutes: 25
respawn: instant
end_of_round: Door opens; time recorded.
core_loop:
- action: Search the room
  reward: Clues
- action: Combine clues to open locks
  reward: New areas
- action: Open the final door
  reward: Escape
objective: Escape before time runs out.
win_condition: Escaped.
lose_condition: Timer ends.
fail_states:
- Wrong codes add time
mechanics:
- Locks
- Codes
- Hidden items
building: 'off'
combat: none
movement:
- walk
- run
- crouch
camera: first_person
in_session_progression: Rooms opened.
persistent_progression: Rooms completed and times.
currencies: []
unlocks:
- New rooms
leaderboard: none
earn_sources:
- Escapes
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- Lock
- Conditional Button
- Item Granter
- Trigger
- Popup Dialog
- Timer
verse_systems:
- Code entry UI
- Puzzle state
scene_graph: false
map_scale: small
memory_notes: Detailed small rooms.
audience: Teens and adults who like puzzles or scares
difficulty: moderate
session_goal: medium
retention_hooks:
- New rooms
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A room full of clues and locks.

## The loop, minute by minute

- **0:00-25:00**: Search, solve, escape.

## What makes it fun

- Aha moments.

## Out of scope

- Combat
