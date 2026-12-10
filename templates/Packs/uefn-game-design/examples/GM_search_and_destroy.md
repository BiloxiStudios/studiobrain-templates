---
template_version: '1.0'
template_category: entity
id: search_and_destroy
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- competitive_shooter
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Search And Destroy
family: competitive_shooter
mode: search_and_destroy
tagline: Plant it or defuse it. No respawns.
inspired_by:
- Search and destroy islands (UEFN)
- Bomb defusal modes (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 10
team_structure: two_teams
team_count: 2
join_in_progress: false
session_minutes: 25
round_count: 12
round_minutes: 2
respawn: none
end_of_round: Teams swap sides at half time; first to seven rounds wins.
core_loop:
- action: Buy or pick a loadout at the round start
  reward: Weapons and utility
- action: Attack a site or hold it without respawns
  reward: Map control
- action: Plant or defuse the device
  reward: The round
- action: Carry the round score forward
  reward: The match
objective: Win more rounds than the other team.
win_condition: First team to seven rounds.
lose_condition: The other team reaches seven rounds first.
fail_states:
- Bomb detonates
- Team eliminated
- Time runs out on attack
mechanics:
- Bomb plant and defuse
- Round economy
- Side swap
building: 'off'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
camera: third_person
in_session_progression: Round money buys better gear.
persistent_progression: Rank rating and stats.
currencies:
- Round money
- XP
unlocks:
- Weapon skins
leaderboard: persistent
earn_sources:
- Round wins
- Eliminations
- Plants and defuses
spend_sinks:
- Weapons and utility each round
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Capture Area
- Timer
- Item Granter
- Vending Machine
- Team Settings & Inventory
- Round Settings
- Score Manager
- HUD Message
verse_systems:
- Plant and defuse state machine
- Round economy
- Side swap at half
scene_graph: false
map_scale: small
memory_notes: Small two-site map; cheap.
audience: Teens and adults who play PvP shooters
difficulty: hard
session_goal: medium
retention_hooks:
- Ranked play
- Team strategy
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A tactical, round based shooter. One team plants a device at one of two sites, the other team stops it. No respawns, so every life matters.

## The loop, minute by minute

- **0:00-0:20**: Buy phase.
- **0:20-1:40**: Attackers take a site; defenders rotate.
- **1:40-2:00**: Plant and retake.

## What makes it fun

- Clutch plays with no respawns.
- Team strategy between rounds.

## Out of scope

- Abilities
- Large maps
