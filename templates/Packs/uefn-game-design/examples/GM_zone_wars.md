---
template_version: '1.0'
template_category: entity
id: zone_wars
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
name: Zone Wars
family: build_and_practice
mode: zone_wars
tagline: Late game every round. Move with the storm.
inspired_by:
- GO GOATED Zone Wars (UEFN)
- TILTED ZONE WARS (UEFN)
platforms:
- uefn
is_primary: false
players_min: 4
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 15
round_count: 10
round_minutes: 1.5
respawn: none
end_of_round: The last player alive scores; the storm pattern changes next round.
core_loop:
- action: Spawn on high ground with a loadout and mats
  reward: A late game start
- action: Rotate with moving storm circles
  reward: Position
- action: Fight the remaining players
  reward: Round points
objective: Score the most rounds.
win_condition: Most round points after the last round.
lose_condition: Someone scores more.
fail_states:
- Storm
- Eliminated
mechanics:
- Moving storm
- Preset materials
- Round scoring
building: 'on'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
- build ramps and walls
camera: third_person
in_session_progression: Round points.
persistent_progression: Wins.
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
- Storm Controller
- Round Settings
- Item Granter
- Player Spawner
- Score Manager
verse_systems:
- Random storm path per round
scene_graph: false
map_scale: small
memory_notes: Small map with terrain; cheap.
audience: Fortnite players who build and want to improve
difficulty: hard
session_goal: quick
retention_hooks:
- Ranked endgame practice
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Practice the final circles of a battle royale over and over. Every round starts late game and the storm moves.

## The loop, minute by minute

- **0:00-15:00**: Ten rounds of endgame.

## What makes it fun

- Endgame practice without a full match.

## Out of scope

- Early game loot
