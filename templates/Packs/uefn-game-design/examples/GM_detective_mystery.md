---
template_version: '1.0'
template_category: entity
id: detective_mystery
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
name: Detective Mystery
family: puzzle_and_horror
mode: detective_mystery
tagline: Gather evidence. Accuse the right suspect.
inspired_by:
- Mystery islands (UEFN)
- Detective games (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 4
team_structure: co_op
team_count: null
join_in_progress: false
session_minutes: 30
round_count: 1
round_minutes: 30
respawn: instant
end_of_round: Accusation and reveal.
core_loop:
- action: Search scenes for evidence
  reward: Clues
- action: Talk to suspects
  reward: Statements
- action: Accuse
  reward: Reveal
objective: Name the culprit.
win_condition: Correct accusation.
lose_condition: Wrong accusation.
fail_states:
- Missed evidence
mechanics:
- Evidence board
- Dialogue
building: 'off'
combat: none
movement:
- walk
- run
- crouch
camera: first_person
in_session_progression: Evidence found.
persistent_progression: Cases solved.
currencies: []
unlocks:
- Cases
leaderboard: none
earn_sources:
- Cases
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- NPC Spawner
- Popup Dialog
- Collectible Object
- HUD Message
verse_systems:
- Evidence board UI
- Dialogue trees
scene_graph: false
map_scale: small
memory_notes: Cheap.
audience: Teens and adults who like puzzles or scares
difficulty: moderate
session_goal: medium
retention_hooks:
- New cases
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Investigate, interview and accuse.

## The loop, minute by minute

- **0:00-30:00**: A case.

## What makes it fun

- Deduction.

## Out of scope

- Combat
