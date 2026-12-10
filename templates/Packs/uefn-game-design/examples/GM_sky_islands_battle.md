---
template_version: '1.0'
template_category: entity
id: sky_islands_battle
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
name: Sky Islands Battle
family: collect_and_raid
mode: sky_islands_battle
tagline: Loot your island. Bridge over. Knock them off.
inspired_by:
- SkyWars (Minecraft servers
- Roblox)
- Sky islands battles (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 12
team_structure: free_for_all
team_count: null
join_in_progress: false
session_minutes: 8
round_count: 1
round_minutes: 8
respawn: none
end_of_round: Last player alive wins.
core_loop:
- action: Loot your island chest
  reward: Gear
- action: Bridge to the middle island
  reward: Better loot
- action: Fight and knock players into the void
  reward: The win
objective: Be last alive.
win_condition: Last alive.
lose_condition: Eliminated or fall.
fail_states:
- Void
mechanics:
- Bridging
- Void
- Mid island loot
building: 'on'
combat: mixed
movement:
- run
- jump
- sprint
camera: third_person
in_session_progression: Gear.
persistent_progression: Wins.
currencies:
- Coins
unlocks:
- Kits
leaderboard: persistent
earn_sources:
- Wins
- Eliminations
spend_sinks:
- Kits
paid_offers: convenience
uefn_devices:
- Chest
- Item Spawner
- Damage Volume
- Player Spawner
- Elimination Manager
verse_systems:
- Island assignment
scene_graph: false
map_scale: small
memory_notes: Small; cheap.
audience: Kids and teens who like collecting and light PvP
difficulty: moderate
session_goal: quick
retention_hooks:
- Short matches
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Every player starts alone on a floating island. Gear up and take the middle.

## The loop, minute by minute

- **0:00-8:00**: Loot, bridge, fight.

## What makes it fun

- Knockoffs are funny.

## Out of scope

- Respawn
