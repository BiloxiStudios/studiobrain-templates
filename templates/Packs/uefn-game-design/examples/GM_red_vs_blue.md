---
template_version: '1.0'
template_category: entity
id: red_vs_blue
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
name: Red Vs Blue
family: build_and_practice
mode: red_vs_blue
tagline: Pick a side. Fight over the middle.
inspired_by:
- MEGA RED VS BLUE (UEFN)
- CRAZY RVB (UEFN)
platforms:
- uefn
is_primary: false
players_min: 8
players_max: 32
team_structure: two_teams
team_count: 2
join_in_progress: true
session_minutes: 15
round_count: 1
round_minutes: 15
respawn: instant
end_of_round: First team to the elimination target wins.
core_loop:
- action: Spawn on your side with a loadout
  reward: A weapon
- action: Push into the middle
  reward: Eliminations
- action: Respawn and push again
  reward: Team score
objective: Reach the team elimination target.
win_condition: Team target reached first.
lose_condition: The other team gets there first.
fail_states:
- Spawn camping
mechanics:
- Big teams
- Instant respawn
- Optional building
building: limited
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
- build ramps and walls
camera: third_person
in_session_progression: Team score.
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
- Team Settings & Inventory
- Player Spawner
- Elimination Manager
- Score Manager
- Barrier
verse_systems:
- Spawn protection
scene_graph: false
map_scale: small
memory_notes: One mirrored map; cheap.
audience: Fortnite players who build and want to improve
difficulty: moderate
session_goal: quick
retention_hooks:
- Big casual fights
- XP
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Two big teams and a symmetrical map. Simple, loud and always busy.

## The loop, minute by minute

- **0:00-15:00**: Constant team fight.

## What makes it fun

- Always action.
- Easy to jump in.

## Out of scope

- Rounds
