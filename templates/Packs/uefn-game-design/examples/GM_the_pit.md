---
template_version: '1.0'
template_category: entity
id: the_pit
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- build_and_practice
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: The Pit
family: build_and_practice
mode: the_pit
tagline: Drop into the pit. Climb the leaderboard.
inspired_by:
- The Pit - Free For All (UEFN)
platforms:
- uefn
is_primary: false
players_min: 4
players_max: 24
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 10
round_count: 1
round_minutes: 10
respawn: instant
end_of_round: Most eliminations wins.
core_loop:
- action: Spawn around the pit rim
  reward: A weapon
- action: Drop in and fight
  reward: Eliminations
- action: Upgrade weapons with eliminations
  reward: Better guns
objective: Most eliminations.
win_condition: Top of the board.
lose_condition: Anyone else on top.
fail_states:
- Third parties
mechanics:
- Weapon upgrade on elimination
- Build fights
building: 'on'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
- build ramps and walls
camera: third_person
in_session_progression: Weapon rarity.
persistent_progression: Level.
currencies:
- XP
unlocks:
- Custom weapon loadouts
- Map variants
leaderboard: persistent
earn_sources:
- Eliminations
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Item Granter
- Elimination Manager
- Player Spawner
- Score Manager
verse_systems:
- Weapon upgrade ladder
scene_graph: false
map_scale: arena
memory_notes: Small; cheap.
audience: Fortnite players who build and want to improve
difficulty: moderate
session_goal: quick
retention_hooks:
- Quick sessions
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A sunken arena where everyone builds and fights at once. Eliminations upgrade your weapon.

## The loop, minute by minute

- **0:00-10:00**: Non-stop fighting.

## What makes it fun

- Chaos with skill.

## Out of scope

- Teams
