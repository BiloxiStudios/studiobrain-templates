---
template_version: '1.0'
template_category: entity
id: surf_and_bhop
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
name: Surf And Bhop
family: movement
mode: surf_and_bhop
tagline: Ride the ramps. Keep your speed.
inspired_by:
- Surf maps (Counter-Strike
- Roblox)
- Surf islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 24
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 15
round_count: null
round_minutes: null
respawn: instant
end_of_round: Stage completion.
core_loop:
- action: Slide along angled ramps
  reward: Speed
- action: Link ramps without stopping
  reward: Momentum
- action: Finish the stage
  reward: A time
objective: Clear stages without losing momentum.
win_condition: Stage cleared.
lose_condition: No hard loss; falling sends you back to the last checkpoint.
fail_states:
- Falling off a ramp
mechanics:
- Air strafing
- Momentum
building: 'off'
combat: none
movement:
- slide
- air strafe
camera: third_person
in_session_progression: Stage.
persistent_progression: Times.
currencies:
- Coins
unlocks:
- Trails
- Skins
leaderboard: persistent
earn_sources:
- Stages
spend_sinks:
- Trails and skins
paid_offers: cosmetic
uefn_devices:
- Movement Modulator
- Player Checkpoint
- Timer
verse_systems:
- Custom slide physics if devices are not enough
scene_graph: false
map_scale: medium
memory_notes: Simple ramps; cheap.
audience: All ages; players who like platforming and beating times
difficulty: hard
session_goal: medium
retention_hooks:
- Skill expression
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Long angled ramps where speed is everything. A niche with dedicated players.

## The loop, minute by minute

- **0:00-15:00**: Stages.

## What makes it fun

- Speed and flow.

## Out of scope

- Combat
