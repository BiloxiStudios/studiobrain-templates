---
template_version: '1.0'
template_category: entity
id: warm_up_island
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
name: Warm Up Island
family: build_and_practice
mode: warm_up_island
tagline: Get your hands warm before ranked.
inspired_by:
- Warm-up and free build islands (UEFN)
platforms:
- uefn
is_primary: false
players_min: 1
players_max: 16
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 15
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; free practice.
core_loop:
- action: Pick a station such as bots or edits
  reward: A drill
- action: Practise
  reward: Muscle memory
- action: Move to the next station
  reward: Variety
objective: Warm up.
win_condition: You feel ready; personal bests saved.
lose_condition: No loss.
fail_states:
- None
mechanics:
- Practice stations
- Bots
- Infinite materials
building: 'on'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
- build ramps and walls
camera: third_person
in_session_progression: Station progress.
persistent_progression: Best scores.
currencies:
- XP
unlocks:
- Custom weapon loadouts
- Map variants
leaderboard: persistent
earn_sources:
- Station completions
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Guard Spawner
- Item Granter
- Teleporter
- Shooting Gallery Target
- HUD Message
verse_systems:
- Station selector
scene_graph: false
map_scale: small
memory_notes: Several stations; keep each small.
audience: Fortnite players who build and want to improve
difficulty: moderate
session_goal: quick
retention_hooks:
- Daily routine
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A practice hub with bots, edit drills and free building in one place.

## The loop, minute by minute

- **0:00-15:00**: Free practice.

## What makes it fun

- Everything in one place.

## Out of scope

- Ranked play
