---
template_version: '1.0'
template_category: entity
id: infection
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
name: Infection
family: social_and_party
mode: infection
tagline: Get caught and you join them.
inspired_by:
- Infection modes (UEFN)
- Infection and zombie tag (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 24
team_structure: one_versus_many
team_count: 2
join_in_progress: false
session_minutes: 10
round_count: 3
round_minutes: 3
respawn: instant
end_of_round: Survivors win if any remain at time.
core_loop:
- action: One player starts as a hunter
  reward: The hunt
- action: Caught players switch sides
  reward: A growing horde
- action: Survive the timer
  reward: The round
objective: Survive, or convert everyone.
win_condition: Survivors at time, or no survivors.
lose_condition: The other side wins.
fail_states:
- Caught
mechanics:
- Team switch on elimination
building: 'off'
combat: mixed
movement:
- run
- jump
camera: third_person
in_session_progression: Team sizes.
persistent_progression: Wins.
currencies:
- Coins
unlocks:
- Emotes
- Skins
leaderboard: session
earn_sources:
- Survival
- Conversions
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Team Settings & Inventory
- Elimination Manager
- Timer
- Class Designer
verse_systems:
- Team switch on elimination
scene_graph: false
map_scale: medium
memory_notes: Cheap.
audience: All ages; friend groups and parties
difficulty: casual
session_goal: quick
retention_hooks:
- Last survivor drama
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

The hunters grow with every catch until the last survivor is cornered.

## The loop, minute by minute

- **0:00-10:00**: Three rounds.

## What makes it fun

- Last survivor moments.

## Out of scope

- Loot
