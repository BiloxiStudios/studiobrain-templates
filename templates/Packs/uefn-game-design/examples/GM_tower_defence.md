---
template_version: '1.0'
template_category: entity
id: tower_defence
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
name: Tower Defence
family: survival_and_coop
mode: tower_defence
tagline: Place towers. Stop the wave. Upgrade.
inspired_by:
- Toilet Tower Defense (Roblox)
- Tower defence islands (UEFN)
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
round_count: 30
round_minutes: 0.8
respawn: none
end_of_round: Waves continue to the final boss.
core_loop:
- action: Place towers along the path
  reward: Defence
- action: Earn cash from each wave
  reward: Cash
- action: Upgrade or add towers
  reward: Stronger defence
objective: Stop every wave.
win_condition: Final wave cleared.
lose_condition: Base health reaches zero.
fail_states:
- Leaks
mechanics:
- Path
- Tower placement
- Upgrades
building: 'off'
combat: none
movement:
- run
- jump
- sprint
- slide
camera: top_down
in_session_progression: Towers and cash.
persistent_progression: Unlocked towers.
currencies:
- Cash
- Gems
unlocks:
- Towers
leaderboard: persistent
earn_sources:
- Waves
spend_sinks:
- Towers
- Upgrades
paid_offers: cosmetic
uefn_devices:
- Creature Spawner
- NPC Spawner
- Button
- HUD Message
- Timer
verse_systems:
- Path following
- Targeting
- Placement grid
scene_graph: true
map_scale: small
memory_notes: Many enemies on path; cap.
audience: Teens and adults who like co-op against AI
difficulty: moderate
session_goal: medium
retention_hooks:
- New towers
- Hard modes
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Classic tower defence with co-op placement and a tower collection.

## The loop, minute by minute

- **0:00-25:00**: Waves.

## What makes it fun

- Planning.

## Out of scope

- Third person combat
