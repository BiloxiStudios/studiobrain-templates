---
template_version: '1.0'
template_category: entity
id: basketball
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- sports_and_physics
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Basketball
family: sports_and_physics
mode: basketball
tagline: Shoot your shot.
inspired_by:
- Practical Basketball and Basketball Legends (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 2
players_max: 10
team_structure: two_teams
team_count: 2
join_in_progress: true
session_minutes: 10
round_count: 1
round_minutes: 8
respawn: instant
end_of_round: First to the target score.
core_loop:
- action: Dribble past defenders
  reward: Space
- action: Shoot with a timing meter
  reward: Points
- action: Defend and rebound
  reward: Possession
objective: Reach the target score.
win_condition: Target reached.
lose_condition: Opponent reaches it.
fail_states:
- Missed shots
mechanics:
- Shot meter
- Dribble moves
building: 'off'
combat: none
movement:
- run
- jump
- dive
camera: third_person
in_session_progression: Score.
persistent_progression: Badges.
currencies:
- Coins
unlocks:
- Skins
- Celebrations
leaderboard: persistent
earn_sources:
- Wins
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Ball Spawner
- Trigger
- Score Manager
- Timer
verse_systems:
- Shot meter
- Possession
scene_graph: false
map_scale: arena
memory_notes: Cheap.
audience: All ages; sports fans and friend groups
difficulty: moderate
session_goal: quick
retention_hooks:
- Badges
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Street basketball with a shot meter.

## The loop, minute by minute

- **0:00-10:00**: A game.

## What makes it fun

- Big shots.

## Out of scope

- Licensed leagues
