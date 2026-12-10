---
template_version: '1.0'
template_category: entity
id: wave_survival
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
name: Wave Survival
family: survival_and_coop
mode: wave_survival
tagline: Hold the line. Every wave is bigger.
inspired_by:
- Wave defence islands (UEFN)
- Wave survival (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 4
team_structure: co_op
team_count: null
join_in_progress: true
session_minutes: 20
round_count: 20
round_minutes: 1
respawn: timed
end_of_round: A short break between waves to buy gear.
core_loop:
- action: Survive a wave of enemies
  reward: Money
- action: Buy weapons and upgrades between waves
  reward: Power
- action: Face harder waves and bosses
  reward: Higher score
objective: Survive as many waves as possible.
win_condition: Clear the final wave.
lose_condition: The whole team is down at once.
fail_states:
- Overrun
- Out of ammo
mechanics:
- Wave scaling
- Shop between waves
- Revives
building: 'off'
combat: mixed
movement:
- run
- jump
- sprint
- slide
camera: third_person
in_session_progression: Weapons and wave number.
persistent_progression: Best wave and unlocks.
currencies:
- Wave money
unlocks:
- Weapons
- Perks
leaderboard: persistent
earn_sources:
- Eliminations
- Wave clears
spend_sinks:
- Weapons
- Upgrades
- Revives
paid_offers: cosmetic
uefn_devices:
- Creature Spawner
- Guard Spawner
- Vending Machine
- Round Settings
- Elimination Manager
- Timer
verse_systems:
- Wave director
- Difficulty scaling
scene_graph: false
map_scale: small
memory_notes: Concurrent enemies; cap them per wave.
audience: Teens and adults who like co-op against AI
difficulty: moderate
session_goal: medium
retention_hooks:
- Record wave
- Unlocks
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A defended space and waves that never stop growing.

## The loop, minute by minute

- **0:00-20:00**: Waves and shop breaks.

## What makes it fun

- Escalation.
- Teamwork.

## Out of scope

- PvP
