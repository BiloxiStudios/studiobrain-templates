---
template_version: '1.0'
template_category: entity
id: chase_escape
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- social_and_party
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Chase Escape
family: social_and_party
mode: chase_escape
tagline: Run. Revive. Don't get caught.
inspired_by:
- Evade (Roblox)
- Nextbot chase games (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 2
players_max: 16
team_structure: co_op
team_count: null
join_in_progress: false
session_minutes: 10
round_count: 5
round_minutes: 2
respawn: none
end_of_round: Survivors score each round.
core_loop:
- action: Run from AI chasers
  reward: Survival
- action: Revive downed friends
  reward: Team points
- action: Survive to the timer
  reward: Points
objective: Survive rounds.
win_condition: Most points.
lose_condition: Fewest.
fail_states:
- Caught
mechanics:
- Momentum movement
- Revives
- AI chasers
building: 'off'
combat: none
movement:
- run
- jump
- slide
- bhop
camera: third_person
in_session_progression: Points.
persistent_progression: Emotes.
currencies:
- Coins
unlocks:
- Emotes
- Skins
leaderboard: session
earn_sources:
- Rounds
- Revives
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- NPC Spawner
- Guard Spawner
- Timer
- Round Settings
verse_systems:
- Chaser AI
scene_graph: false
map_scale: medium
memory_notes: Chasers; cap.
audience: All ages; friend groups and parties
difficulty: casual
session_goal: quick
retention_hooks:
- Movement
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Movement-heavy escape from relentless AI chasers.

## The loop, minute by minute

- **0:00-10:00**: Rounds.

## What makes it fun

- Close calls.

## Out of scope

- Weapons
