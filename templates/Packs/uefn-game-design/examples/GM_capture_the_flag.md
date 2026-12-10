---
template_version: '1.0'
template_category: entity
id: capture_the_flag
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
name: Capture The Flag
family: competitive_shooter
mode: capture_the_flag
tagline: Grab their flag. Bring it home.
inspired_by:
- Capture the flag islands (UEFN)
- Capture the Flag (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 16
team_structure: two_teams
team_count: 2
join_in_progress: true
session_minutes: 12
round_count: 1
round_minutes: 12
respawn: timed
end_of_round: First team to three captures, or the team ahead when time ends, wins.
core_loop:
- action: Leave base and push into the enemy half
  reward: Map position
- action: Take the enemy flag
  reward: A carrier to protect
- action: Return it to your base while your flag is home
  reward: A capture
objective: Capture the enemy flag three times.
win_condition: Three captures or the lead at time.
lose_condition: The other team does it first.
fail_states:
- Carrier eliminated
- Own flag stolen
mechanics:
- Flag carry and return
- Timed respawn
building: 'off'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
camera: third_person
in_session_progression: Team captures.
persistent_progression: Captures and returns stats.
currencies:
- XP
unlocks:
- Flag sprays
leaderboard: persistent
earn_sources:
- Captures
- Returns
- Eliminations
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Capture Item Spawner
- Capture Area
- Team Settings & Inventory
- Player Spawner
- Score Manager
- Map Indicator
verse_systems:
- Flag state and auto-return
scene_graph: false
map_scale: small
memory_notes: Two mirrored bases; cheap.
audience: Teens and adults who play PvP shooters
difficulty: moderate
session_goal: medium
retention_hooks:
- Team roles
- Clutch returns
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Two bases, two flags. Steal theirs and bring it home while you defend your own.

## The loop, minute by minute

- **0:00-2:00**: Teams scout and set defence.
- **2:00-10:00**: Raids and returns.
- **10:00-12:00**: Final push.

## What makes it fun

- Clear roles for attackers and defenders.
- Big swings when a carrier escapes.

## Out of scope

- Vehicles
