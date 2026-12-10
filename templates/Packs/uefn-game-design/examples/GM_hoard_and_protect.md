---
template_version: '1.0'
template_category: entity
id: hoard_and_protect
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- collect_and_raid
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Hoard And Protect
family: collect_and_raid
mode: hoard_and_protect
tagline: Fill your vault. Raid theirs before time runs out.
inspired_by:
- Team treasure and vault raid islands (UEFN)
- Base raid games (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 16
team_structure: two_teams
team_count: 2
join_in_progress: true
session_minutes: 15
round_count: 1
round_minutes: 15
respawn: timed
end_of_round: Team with the most in its vault wins.
core_loop:
- action: Collect treasure around the map
  reward: Carried treasure
- action: Deposit it in your vault
  reward: Score
- action: Raid the enemy vault
  reward: Their score drops and yours rises
objective: Have the most treasure at the end.
win_condition: Higher vault total.
lose_condition: Lower vault total.
fail_states:
- Carrier eliminated drops treasure
mechanics:
- Carry and drop
- Vault
- Raids
building: limited
combat: ranged
movement:
- run
- jump
- sprint
camera: third_person
in_session_progression: Vault total.
persistent_progression: Wins.
currencies:
- Treasure
unlocks:
- Vault skins
leaderboard: persistent
earn_sources:
- Deposits
- Raids
spend_sinks:
- Defences
paid_offers: convenience
uefn_devices:
- Capture Item Spawner
- Capture Area
- Score Manager
- Team Settings & Inventory
- Timer
verse_systems:
- Vault totals
- Drop on elimination
scene_graph: false
map_scale: medium
memory_notes: Cheap.
audience: Kids and teens who like collecting and light PvP
difficulty: moderate
session_goal: medium
retention_hooks:
- Team strategy
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Two teams gather treasure into vaults and raid each other.

## The loop, minute by minute

- **0:00-15:00**: Gather, defend, raid.

## What makes it fun

- Big swings.

## Out of scope

- Persistent bases
