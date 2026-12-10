---
template_version: '1.0'
template_category: entity
id: roguelike_run
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- survival_and_coop
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Roguelike Run
family: survival_and_coop
mode: roguelike_run
tagline: One life. Random upgrades. Go deeper.
inspired_by:
- Roguelike islands (UEFN)
- Roguelikes (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 4
team_structure: co_op
team_count: null
join_in_progress: true
session_minutes: 25
round_count: 1
round_minutes: 25
respawn: none
end_of_round: Run ends on death; meta currency kept.
core_loop:
- action: Clear a random room
  reward: A choice of upgrades
- action: Build a run
  reward: Synergies
- action: Die or win
  reward: Meta currency
objective: Beat the final floor.
win_condition: Final floor cleared.
lose_condition: Death ends the run.
fail_states:
- Death
mechanics:
- Random rooms
- Upgrade picks
- Meta progression
building: 'off'
combat: mixed
movement:
- run
- jump
- sprint
- slide
camera: third_person
in_session_progression: Run upgrades.
persistent_progression: Meta unlocks.
currencies:
- Meta currency
unlocks:
- Starting perks
leaderboard: persistent
earn_sources:
- Run depth
spend_sinks:
- Meta unlocks
paid_offers: cosmetic
uefn_devices:
- Guard Spawner
- Teleporter
- Button
- HUD Message
verse_systems:
- Room generator
- Upgrade pool
scene_graph: true
map_scale: medium
memory_notes: Prefab rooms; stream.
audience: Teens and adults who like co-op against AI
difficulty: hard
session_goal: medium
retention_hooks:
- Build variety
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Every run is different, death resets it, and a meta layer keeps you coming back.

## The loop, minute by minute

- **0:00-25:00**: A run.

## What makes it fun

- Variety.

## Out of scope

- Save mid-run
