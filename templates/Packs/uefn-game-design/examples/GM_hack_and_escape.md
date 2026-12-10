---
template_version: '1.0'
template_category: entity
id: hack_and_escape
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
name: Hack And Escape
family: puzzle_and_horror
mode: hack_and_escape
tagline: Hack the computers. Open the exits. Run.
inspired_by:
- Flee the Facility (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 3
players_max: 5
team_structure: one_versus_many
team_count: 2
join_in_progress: false
session_minutes: 12
round_count: 1
round_minutes: 10
respawn: none
end_of_round: Escape or capture.
core_loop:
- action: Hack computers with a timing check
  reward: Progress
- action: Avoid the hunter and rescue frozen friends
  reward: Survival
- action: Open exits and escape
  reward: The round
objective: Escape or capture.
win_condition: Side goal.
lose_condition: Side fails.
fail_states:
- Caught
mechanics:
- Hacking minigame
- Freeze pods
building: 'off'
combat: none
movement:
- walk
- run
- crouch
camera: third_person
in_session_progression: Computers hacked.
persistent_progression: Hammers and gems.
currencies:
- Credits
unlocks:
- Hammer skins
leaderboard: none
earn_sources:
- Rounds
spend_sinks:
- Cosmetics
paid_offers: cosmetic
uefn_devices:
- Button
- Conditional Button
- Team Settings & Inventory
- Barrier
verse_systems:
- Hack minigame
scene_graph: false
map_scale: small
memory_notes: Cheap.
audience: Teens and adults who like puzzles or scares
difficulty: moderate
session_goal: medium
retention_hooks:
- Roles
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A classic asymmetric loop around hacking minigames.

## The loop, minute by minute

- **0:00-12:00**: The round.

## What makes it fun

- Tension.

## Out of scope

- Weapons
