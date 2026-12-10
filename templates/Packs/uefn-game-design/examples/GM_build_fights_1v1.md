---
template_version: '1.0'
template_category: entity
id: build_fights_1v1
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
name: 1v1 Build Fights
family: build_and_practice
mode: build_fights_1v1
tagline: You and one rival. Build higher. Shoot first.
inspired_by:
- 1v1 Build Fight (UEFN)
- 1v1 Build Fights islands (UEFN)
platforms:
- uefn
is_primary: false
players_min: 2
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 10
round_count: 9
round_minutes: 1
respawn: instant
end_of_round: Arena resets after each elimination.
core_loop:
- action: Get paired with an opponent
  reward: A duel
- action: Build and fight for high ground
  reward: Advantage
- action: Eliminate them
  reward: A point
objective: Win duels.
win_condition: First to the target score in your pair.
lose_condition: Opponent scores first.
fail_states:
- Losing high ground
mechanics:
- Build fights
- Arena pairs
building: 'on'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
- build ramps and walls
camera: third_person
in_session_progression: Score in the pair.
persistent_progression: Wins and streaks.
currencies:
- XP
unlocks:
- Custom weapon loadouts
- Map variants
leaderboard: persistent
earn_sources:
- Wins
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Item Granter
- Player Spawner
- Elimination Manager
- Score Manager
- Barrier
verse_systems:
- Pairing players into arenas
scene_graph: false
map_scale: arena
memory_notes: Several small arenas; cheap.
audience: Fortnite players who build and want to improve
difficulty: hard
session_goal: quick
retention_hooks:
- Rivalries
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Head to head build fights. Players are paired into arenas and duel for score.

## The loop, minute by minute

- **0:00-10:00**: Repeated duels.

## What makes it fun

- Fair fights.
- Skill shows.

## Out of scope

- Teams
