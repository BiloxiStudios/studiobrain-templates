---
template_version: '1.0'
template_category: entity
id: speedrun
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- movement
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Speedrun Course
family: movement
mode: speedrun
tagline: Every millisecond counts.
inspired_by:
- Speedrun islands (UEFN)
- Speed Run 4 (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 16
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 15
round_count: null
round_minutes: null
respawn: instant
end_of_round: Time posted to leaderboard.
core_loop:
- action: Start the timer
  reward: A run
- action: Run the course
  reward: A time
- action: Learn faster routes
  reward: Better times
objective: Set the fastest time.
win_condition: Top of the leaderboard.
lose_condition: No hard loss; falling sends you back to the last checkpoint.
fail_states:
- Mistakes cost time
mechanics:
- Timer
- Ghost of best run
- Leaderboard
building: 'off'
combat: none
movement:
- run
- jump
- sprint
camera: third_person
in_session_progression: Split times.
persistent_progression: Best time.
currencies:
- Coins
unlocks:
- Trails
- Skins
leaderboard: persistent
earn_sources:
- Completions
spend_sinks:
- Trails and skins
paid_offers: cosmetic
uefn_devices:
- Race Manager
- Race Checkpoint
- Timer
- Player Spawner
verse_systems:
- Splits
- Persisted best time
scene_graph: false
map_scale: medium
memory_notes: Courses; moderate.
audience: All ages; players who like platforming and beating times
difficulty: hard
session_goal: medium
retention_hooks:
- Leaderboards
- Routes
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Courses built to be run again and again, with splits and a global board.

## The loop, minute by minute

- **0:00-15:00**: Repeated runs.

## What makes it fun

- Mastery.

## Out of scope

- Random hazards
