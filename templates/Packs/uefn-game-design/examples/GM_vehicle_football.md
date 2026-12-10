---
template_version: '1.0'
template_category: entity
id: vehicle_football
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
name: Vehicle Football
family: sports_and_physics
mode: vehicle_football
tagline: Drive into the ball. Score.
inspired_by:
- Rocket League (Fortnite)
- Car soccer islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 2
players_max: 8
team_structure: two_teams
team_count: 2
join_in_progress: true
session_minutes: 6
round_count: 1
round_minutes: 5
respawn: instant
end_of_round: Most goals wins; overtime on a tie.
core_loop:
- action: Drive and boost to the ball
  reward: Possession
- action: Hit the ball toward the goal
  reward: Goals
- action: Defend your goal
  reward: Wins
objective: Score more goals.
win_condition: More goals at time.
lose_condition: Fewer goals.
fail_states:
- Own goals
mechanics:
- Ball physics
- Boost
- Aerials
building: 'off'
combat: none
movement:
- drive
- boost
- jump
- flip
camera: third_person
in_session_progression: Score.
persistent_progression: Rank.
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
- Vehicle Spawner
- Capture Area
- Score Manager
- Timer
verse_systems:
- Kickoff reset
scene_graph: false
map_scale: arena
memory_notes: Cheap.
audience: All ages; sports fans and friend groups
difficulty: moderate
session_goal: quick
retention_hooks:
- Ranked
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Football with rocket cars.

## The loop, minute by minute

- **0:00-6:00**: A match.

## What makes it fun

- Aerial goals.

## Out of scope

- Weapons
