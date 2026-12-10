---
template_version: '1.0'
template_category: entity
id: domination
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- competitive_shooter
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Domination
family: competitive_shooter
mode: domination
tagline: Hold the points. Hold the lead.
inspired_by:
- Domination islands (UEFN)
- Point capture shooters (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 6
players_max: 16
team_structure: two_teams
team_count: 2
join_in_progress: true
session_minutes: 10
round_count: 1
round_minutes: 10
respawn: timed
end_of_round: First team to the score target wins.
core_loop:
- action: Move to one of three capture points
  reward: Map position
- action: Stand in the zone to capture it
  reward: Points every second you hold it
- action: Defend or retake points
  reward: A score lead
objective: Reach the score target by holding points.
win_condition: Your team reaches the target first.
lose_condition: The other team does.
fail_states:
- Losing all points
mechanics:
- Capture zones
- Score over time
building: 'off'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
camera: third_person
in_session_progression: Points held.
persistent_progression: Captures and level.
currencies:
- XP
unlocks:
- Weapon wraps
leaderboard: persistent
earn_sources:
- Captures
- Defends
- Eliminations
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Capture Area
- Score Manager
- Team Settings & Inventory
- Player Spawner
- Map Indicator
- Timer
verse_systems:
- Score tick per held zone
scene_graph: false
map_scale: small
memory_notes: Small map; cheap.
audience: Teens and adults who play PvP shooters
difficulty: moderate
session_goal: quick
retention_hooks:
- Team play
- Streaks
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Three zones on the map. The more you hold, the faster your score climbs.

## The loop, minute by minute

- **0:00-1:00**: Rush to the points.
- **1:00-10:00**: Back and forth over the middle point.

## What makes it fun

- Constant objectives.
- Flank plays matter.

## Out of scope

- One-life rounds
