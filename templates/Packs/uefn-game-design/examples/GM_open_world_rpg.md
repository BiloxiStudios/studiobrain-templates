---
template_version: '1.0'
template_category: entity
id: open_world_rpg
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- roleplay_and_world
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Open World RPG
family: roleplay_and_world
mode: open_world_rpg
tagline: Level up. Sail the world. Beat the bosses.
inspired_by:
- Blox Fruits (Roblox)
- Open world adventure islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 24
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 45
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; free play.
core_loop:
- action: Take quests from NPCs
  reward: XP and money
- action: Level up and find powers
  reward: Stronger character
- action: Travel to harder islands
  reward: Bosses and rare drops
objective: Reach the level cap and beat world bosses.
win_condition: Level cap and final boss.
lose_condition: Defeat sends you back to a spawn.
fail_states:
- Defeated by stronger enemies
mechanics:
- Levels
- Quests
- Abilities
- Bosses
building: 'off'
combat: abilities
movement:
- run
- jump
- drive
camera: third_person
in_session_progression: Level.
persistent_progression: Level, powers, items.
currencies:
- Money
- Fragments
unlocks:
- Islands
- Powers
leaderboard: persistent
earn_sources:
- Quests
- Bosses
spend_sinks:
- Powers
- Weapons
paid_offers: cosmetic
uefn_devices:
- NPC Spawner
- Guard Spawner
- Popup Dialog
- Tracker
- Teleporter
- Vehicle Spawner
verse_systems:
- Quest system
- Level curve
- Ability system
scene_graph: true
map_scale: open_world
memory_notes: Many islands; stream regions.
audience: Kids and teens who like social play and dress-up
difficulty: moderate
session_goal: long
retention_hooks:
- Rare powers
- Updates
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A big grind-based adventure with levels, powers and bosses.

## The loop, minute by minute

- **0:00-45:00**: Quests and levels.

## What makes it fun

- Getting stronger.

## Out of scope

- Full narrative cutscenes
