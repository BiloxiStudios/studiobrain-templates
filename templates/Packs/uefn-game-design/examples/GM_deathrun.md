---
template_version: '1.0'
template_category: entity
id: deathrun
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
name: Deathrun
family: movement
mode: deathrun
tagline: Runners race the traps. One player pulls the levers.
inspired_by:
- Deathrun islands (UEFN)
- Deathrun (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 16
team_structure: one_versus_many
team_count: 2
join_in_progress: true
session_minutes: 12
round_count: 5
round_minutes: 2.5
respawn: none
end_of_round: Runners who reach the end score; the trapper scores for each runner caught.
core_loop:
- action: Runners sprint through a trapped corridor
  reward: Distance
- action: The trapper triggers traps as runners pass
  reward: Eliminations
- action: Survivors reach the end
  reward: Points and a chance to be the trapper
objective: Reach the end, or catch every runner as the trapper.
win_condition: Most points after all rounds.
lose_condition: Fewer points.
fail_states:
- Caught by a trap
mechanics:
- Player-triggered traps
- Asymmetric roles
building: 'off'
combat: none
movement:
- run
- jump
- sprint
camera: third_person
in_session_progression: Round points.
persistent_progression: Wins.
currencies:
- Coins
unlocks:
- Trails
- Skins
leaderboard: persistent
earn_sources:
- Finishes
- Trap eliminations
spend_sinks:
- Trails and skins
paid_offers: cosmetic
uefn_devices:
- Button
- Trigger
- Damage Volume
- Prop Mover
- Team Settings & Inventory
- Round Settings
verse_systems:
- Trapper rotation
- Trap cooldowns
scene_graph: false
map_scale: small
memory_notes: Many moving traps; keep mover count modest.
audience: All ages; players who like platforming and beating times
difficulty: moderate
session_goal: medium
retention_hooks:
- Role swap
- Laughs
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A corridor full of traps and one player at the levers. Everyone else runs.

## The loop, minute by minute

- **0:00-12:00**: Five rounds with a new trapper each time.

## What makes it fun

- Social chaos.
- Clear roles.

## Out of scope

- Weapons
