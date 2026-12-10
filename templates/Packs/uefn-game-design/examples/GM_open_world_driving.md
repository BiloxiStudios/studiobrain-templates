---
template_version: '1.0'
template_category: entity
id: open_world_driving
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
name: Open World Driving
family: movement
mode: open_world_driving
tagline: Pick a car. Go anywhere.
inspired_by:
- Car driving islands (UEFN)
- Driving Empire and Car Dealership Tycoon (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 32
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 30
round_count: null
round_minutes: null
respawn: instant
end_of_round: Free roam; no rounds.
core_loop:
- action: Pick or buy a car
  reward: A vehicle
- action: Drive, race and do stunts
  reward: Cash
- action: Buy new cars and upgrades
  reward: A better garage
objective: Build a car collection.
win_condition: Own the car you wanted.
lose_condition: No loss.
fail_states:
- Crashes
mechanics:
- Free roam
- Car shop
- Street races
building: 'off'
combat: none
movement:
- drive
- run
camera: third_person
in_session_progression: Cash.
persistent_progression: Garage.
currencies:
- Cash
unlocks:
- Cars
- Paint
leaderboard: persistent
earn_sources:
- Races
- Stunts
- Deliveries
spend_sinks:
- Cars
- Upgrades
paid_offers: convenience
uefn_devices:
- Vehicle Spawner
- Vending Machine
- Race Manager
- Map Indicator
verse_systems:
- Garage save
- Car shop
scene_graph: false
map_scale: open_world
memory_notes: Large map and many cars; limit active vehicles.
audience: All ages; players who like platforming and beating times
difficulty: moderate
session_goal: long
retention_hooks:
- Car collection
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A big map, a garage and street races. Earn cash and fill the garage.

## The loop, minute by minute

- **0:00-30:00**: Free roam and races.

## What makes it fun

- Freedom.

## Out of scope

- Combat
