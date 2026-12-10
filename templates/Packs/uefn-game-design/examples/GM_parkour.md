---
template_version: '1.0'
template_category: entity
id: parkour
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
name: Parkour Map
family: movement
mode: parkour
tagline: Flow through the city.
inspired_by:
- Seasonal parkour islands (UEFN)
- Parkour (Roblox)
platforms:
- uefn
- roblox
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
end_of_round: Courses can be replayed for time.
core_loop:
- action: Run a course using mantles and slides
  reward: Progress
- action: Find shortcuts
  reward: Faster times
- action: Collect hidden items
  reward: Unlocks
objective: Finish courses and find collectibles.
win_condition: Course complete.
lose_condition: No hard loss; falling sends you back to the last checkpoint.
fail_states:
- Falling
mechanics:
- Mantle
- Slide
- Momentum
- Collectibles
building: 'off'
combat: none
movement:
- run
- jump
- mantle
- slide
- wall climb
camera: third_person
in_session_progression: Course progress.
persistent_progression: Collectibles and times.
currencies:
- Coins
unlocks:
- Trails
- Skins
leaderboard: persistent
earn_sources:
- Courses
- Collectibles
spend_sinks:
- Trails and skins
paid_offers: cosmetic
uefn_devices:
- Player Checkpoint
- Collectible Object
- Movement Modulator
- Bouncer
- Timer
verse_systems:
- Collectible save
scene_graph: false
map_scale: medium
memory_notes: Themed props such as winter decorations; use instancing.
audience: All ages; players who like platforming and beating times
difficulty: moderate
session_goal: medium
retention_hooks:
- Seasonal themes
- Collectibles
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Flowing courses built for Fortnite's mantle and slide moves, often themed for a season.

## The loop, minute by minute

- **0:00-15:00**: Courses and collectible hunting.

## What makes it fun

- Movement feels good.

## Out of scope

- Combat
