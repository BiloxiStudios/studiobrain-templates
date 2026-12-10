---
template_version: '1.0'
template_category: entity
id: boss_rush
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
name: Boss Rush
family: survival_and_coop
mode: boss_rush
tagline: One boss after another.
inspired_by:
- Boss fight islands (UEFN)
- Boss battles (Roblox)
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
round_count: 6
round_minutes: 3
respawn: limited_lives
end_of_round: Short shop between bosses.
core_loop:
- action: Fight a boss with phases
  reward: Loot
- action: Upgrade between fights
  reward: Power
- action: Face the next boss
  reward: Progress
objective: Beat every boss.
win_condition: Last boss down.
lose_condition: Team out of lives.
fail_states:
- Wiped
mechanics:
- Boss phases
- Telegraphs
building: 'off'
combat: mixed
movement:
- run
- jump
- sprint
- slide
camera: third_person
in_session_progression: Bosses beaten.
persistent_progression: Fastest clears.
currencies:
- Coins
unlocks:
- Weapons
leaderboard: persistent
earn_sources:
- Boss kills
spend_sinks:
- Upgrades
paid_offers: cosmetic
uefn_devices:
- Guard Spawner
- NPC Spawner
- Vending Machine
- HUD Message
verse_systems:
- Boss phase AI
scene_graph: false
map_scale: arena
memory_notes: Boss VFX.
audience: Teens and adults who like co-op against AI
difficulty: hard
session_goal: medium
retention_hooks:
- Speed clears
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Just the boss fights, back to back.

## The loop, minute by minute

- **0:00-20:00**: Six bosses.

## What makes it fun

- Pattern learning.

## Out of scope

- Exploration
