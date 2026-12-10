---
template_version: '1.0'
template_category: entity
id: lucky_block_battle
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
name: Lucky Block Battle
family: collect_and_raid
mode: lucky_block_battle
tagline: Break the block. Get lucky. Or don't.
inspired_by:
- Lucky Block battlegrounds (Roblox)
- Lucky block islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: false
session_minutes: 10
round_count: 1
round_minutes: 10
respawn: none
end_of_round: Last player standing wins.
core_loop:
- action: Break lucky blocks
  reward: A random item or a trap
- action: Use what you got
  reward: Fights
- action: Survive
  reward: The win
objective: Be last alive.
win_condition: Last alive.
lose_condition: Eliminated.
fail_states:
- Bad luck traps
mechanics:
- Random rewards
- Traps
building: 'off'
combat: mixed
movement:
- run
- jump
- sprint
camera: third_person
in_session_progression: Items.
persistent_progression: Wins.
currencies:
- Coins
unlocks:
- Block types
leaderboard: persistent
earn_sources:
- Wins
spend_sinks:
- Block types
paid_offers: convenience
uefn_devices:
- Item Spawner
- Button
- Explosive
- Elimination Manager
verse_systems:
- Weighted random outcome table
scene_graph: false
map_scale: small
memory_notes: Cheap.
audience: Kids and teens who like collecting and light PvP
difficulty: moderate
session_goal: quick
retention_hooks:
- Surprises
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Every block is a gamble. Some give legendary weapons, some explode.

## The loop, minute by minute

- **0:00-10:00**: Break and fight.

## What makes it fun

- Surprise.

## Out of scope

- Persistent loadouts
