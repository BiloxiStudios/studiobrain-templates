---
template_version: '1.0'
template_category: entity
id: battlegrounds_brawler
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- sports_and_physics
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Battlegrounds Brawler
family: sports_and_physics
mode: battlegrounds_brawler
tagline: Pick a fighter. Combo everyone.
inspired_by:
- The Strongest Battlegrounds and Jujutsu Shenanigans (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 24
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 15
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; free for all.
core_loop:
- action: Choose a character with a move set
  reward: Abilities
- action: Combo and fight anyone
  reward: Kills
- action: Fill your ultimate meter
  reward: Awakening
objective: Get kills.
win_condition: Kill streaks.
lose_condition: No hard loss.
fail_states:
- Combo'd
mechanics:
- Move sets
- Ultimates
- Free for all
building: 'off'
combat: abilities
movement:
- run
- jump
- dive
camera: third_person
in_session_progression: Ultimate meter.
persistent_progression: Characters.
currencies:
- Coins
unlocks:
- Skins
- Celebrations
leaderboard: persistent
earn_sources:
- Kills
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Class Designer
- Input Trigger
- Elimination Manager
verse_systems:
- Ability move sets
- Combo detection
scene_graph: false
map_scale: arena
memory_notes: Ability VFX.
audience: All ages; sports fans and friend groups
difficulty: hard
session_goal: quick
retention_hooks:
- New characters
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A free-for-all brawler with anime-style move sets.

## The loop, minute by minute

- **0:00-15:00**: Fighting.

## What makes it fun

- Flashy combos.

## Out of scope

- Copyrighted characters
