---
template_version: '1.0'
template_category: entity
id: kart_racing
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- movement
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Kart Racing
family: movement
mode: kart_racing
tagline: Grab an item. Ruin someone's lap.
inspired_by:
- Kart racing islands (UEFN)
- Kart games (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 2
players_max: 12
team_structure: free_for_all
team_count: null
join_in_progress: false
session_minutes: 10
round_count: 4
round_minutes: 2.5
respawn: instant
end_of_round: Cup points by position.
core_loop:
- action: Drive through item boxes
  reward: A random item
- action: Use items on rivals
  reward: Position
- action: Finish the race
  reward: Cup points
objective: Win the cup.
win_condition: Most cup points.
lose_condition: No hard loss; falling sends you back to the last checkpoint.
fail_states:
- Hit by items
mechanics:
- Item boxes
- Catch-up items
building: 'off'
combat: abilities
movement:
- drive
- drift
camera: third_person
in_session_progression: Position and item.
persistent_progression: Kart unlocks.
currencies:
- Coins
unlocks:
- Trails
- Skins
leaderboard: persistent
earn_sources:
- Placements
spend_sinks:
- Trails and skins
paid_offers: cosmetic
uefn_devices:
- Race Manager
- Race Checkpoint
- Vehicle Spawner
- Item Spawner
verse_systems:
- Item roll weighted by position
scene_graph: false
map_scale: medium
memory_notes: Tracks; moderate.
audience: All ages; families
difficulty: casual
session_goal: medium
retention_hooks:
- Cups
- Karts
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Light-hearted kart racing with items that keep everyone in the race.

## The loop, minute by minute

- **0:00-10:00**: Four races.

## What makes it fun

- Anyone can win.

## Out of scope

- Realistic physics
