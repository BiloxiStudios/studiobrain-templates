---
template_version: '1.0'
template_category: entity
id: stealth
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
name: Stealth Heist
family: puzzle_and_horror
mode: stealth
tagline: Don't be seen. Take the prize.
inspired_by:
- Heist islands (UEFN)
- Jailbreak heists (Roblox)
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
respawn: limited_lives
end_of_round: Escape or capture.
core_loop:
- action: Plan a route past guards
  reward: A plan
- action: Sneak and disable cameras
  reward: Access
- action: Grab the prize and escape
  reward: Score
objective: Steal and escape unseen.
win_condition: Escaped with the prize.
lose_condition: Captured.
fail_states:
- Alarm
mechanics:
- Vision cones
- Alarms
- Disguises
building: 'off'
combat: none
movement:
- walk
- run
- crouch
camera: third_person
in_session_progression: Loot.
persistent_progression: Heists done.
currencies: []
unlocks:
- Gadgets
leaderboard: none
earn_sources:
- Heists
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- Guard Spawner
- Sentry
- Trigger
- Lock
- Barrier
verse_systems:
- Alarm state
scene_graph: false
map_scale: small
memory_notes: Guards.
audience: Teens and adults who like puzzles or scares
difficulty: hard
session_goal: medium
retention_hooks:
- Perfect runs
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Sneak past guards and cameras to steal a prize.

## The loop, minute by minute

- **0:00-20:00**: The heist.

## What makes it fun

- Tension.

## Out of scope

- Open combat
