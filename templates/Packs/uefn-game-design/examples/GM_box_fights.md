---
template_version: '1.0'
template_category: entity
id: box_fights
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
name: Box Fights
family: build_and_practice
mode: box_fights
tagline: One box. Edit, peek, win the round.
inspired_by:
- BOX PVP (UEFN)
- MEME BOX PVP box fights (UEFN)
platforms:
- uefn
is_primary: false
players_min: 2
players_max: 8
team_structure: two_teams
team_count: 2
join_in_progress: true
session_minutes: 10
round_count: 15
round_minutes: 0.7
respawn: none
end_of_round: Builds reset and both teams respawn in their boxes.
core_loop:
- action: Spawn inside a pre-built box with a loadout
  reward: A known start
- action: Edit and build to take the other team's box
  reward: Position
- action: Win the fight
  reward: The round
objective: Win more rounds than the other team.
win_condition: First team to the round target.
lose_condition: The other team gets there first.
fail_states:
- Eliminated in the round
mechanics:
- Pre-built boxes
- Build and edit
- Round reset
building: 'on'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
- build ramps and walls
camera: third_person
in_session_progression: Round score.
persistent_progression: Win stats and level.
currencies:
- XP
unlocks:
- Custom weapon loadouts
- Map variants
leaderboard: persistent
earn_sources:
- Round wins
- Eliminations
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Round Settings
- Team Settings & Inventory
- Item Granter
- Barrier
- Elimination Manager
- Score Manager
verse_systems:
- Build reset between rounds
scene_graph: false
map_scale: arena
memory_notes: Tiny; cheap.
audience: Fortnite players who build and want to improve
difficulty: hard
session_goal: quick
retention_hooks:
- Practice with friends
- Win streaks
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Close-range fights inside and around a box. The best editor wins.

## The loop, minute by minute

- **0:00-10:00**: About fifteen short rounds.

## What makes it fun

- Mechanical skill shows.
- Short rounds.

## Out of scope

- Looting
