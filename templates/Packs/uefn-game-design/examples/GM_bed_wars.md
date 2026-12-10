---
template_version: '1.0'
template_category: entity
id: bed_wars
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
name: Bed Wars
family: collect_and_raid
mode: bed_wars
tagline: Protect your bed. Break theirs.
inspired_by:
- Bed Wars (UEFN)
- BedWars (Roblox)
- Bed Wars (Minecraft servers)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 16
team_structure: many_teams
team_count: 4
join_in_progress: false
session_minutes: 15
round_count: 1
round_minutes: 15
respawn: timed
end_of_round: The last team standing wins.
core_loop:
- action: Collect resources from your island generator
  reward: Resources
- action: Buy blocks and gear
  reward: Defence and weapons
- action: Bridge to enemy islands and break their bed
  reward: They stop respawning
- action: Eliminate players without beds
  reward: The win
objective: Be the last team with players alive.
win_condition: Every other team eliminated.
lose_condition: Your bed is broken and your team is eliminated.
fail_states:
- Bed destroyed
- Falling into the void
mechanics:
- Resource generators
- Shop
- Bed respawn rule
- Bridging
building: 'on'
combat: mixed
movement:
- run
- jump
- sprint
camera: third_person
in_session_progression: Gear tier.
persistent_progression: Wins and kits.
currencies:
- Iron
- Gold
- Emeralds
unlocks:
- Kits
leaderboard: persistent
earn_sources:
- Generators
- Eliminations
spend_sinks:
- Blocks
- Weapons
- Upgrades
paid_offers: convenience
uefn_devices:
- Item Spawner
- Vending Machine
- Team Settings & Inventory
- Elimination Manager
- Damage Volume
- Player Spawner
verse_systems:
- Bed state per team
- Respawn gate
- Generator tiers
scene_graph: false
map_scale: medium
memory_notes: Player-placed blocks; cap build count.
audience: Kids and teens who like collecting and light PvP
difficulty: moderate
session_goal: medium
retention_hooks:
- Team play
- Kits
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Each team protects a bed on a floating island. While the bed stands they respawn.

## The loop, minute by minute

- **0:00-3:00**: Gather and defend.
- **3:00-12:00**: Rush beds.
- **12:00-15:00**: Final fights.

## What makes it fun

- Clear goal.
- Strategy.

## Out of scope

- Large maps
