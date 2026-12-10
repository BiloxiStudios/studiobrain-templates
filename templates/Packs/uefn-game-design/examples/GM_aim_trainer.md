---
template_version: '1.0'
template_category: entity
id: aim_trainer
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
name: Aim Trainer
family: build_and_practice
mode: aim_trainer
tagline: Hit the targets. Raise your score.
inspired_by:
- Aim training islands (UEFN)
- Aim trainers (Roblox)
platforms:
- uefn
- roblox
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
end_of_round: Score saved after each drill.
core_loop:
- action: Pick a drill
  reward: A target pattern
- action: Hit as many targets as possible
  reward: Score
- action: Compare with best
  reward: Motivation
objective: Beat your best score.
win_condition: New best.
lose_condition: No loss.
fail_states:
- Missed shots lower accuracy
mechanics:
- Moving targets
- Accuracy tracking
building: 'off'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
- build ramps and walls
camera: third_person
in_session_progression: Drill score.
persistent_progression: Best scores per drill.
currencies:
- XP
unlocks:
- Custom weapon loadouts
- Map variants
leaderboard: persistent
earn_sources:
- Drill completions
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Shooting Gallery Target
- Score Manager
- Timer
- Item Granter
verse_systems:
- Target spawn patterns
- Accuracy stats
scene_graph: false
map_scale: arena
memory_notes: Tiny; cheap.
audience: Fortnite players who build and want to improve
difficulty: moderate
session_goal: quick
retention_hooks:
- Daily drills
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Drills of static and moving targets with a score and accuracy readout.

## The loop, minute by minute

- **0:00-10:00**: Several drills.

## What makes it fun

- Visible progress.

## Out of scope

- PvP
