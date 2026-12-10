---
template_version: '1.0'
template_category: entity
id: difficulty_chart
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
name: Difficulty Chart Obby
family: movement
mode: difficulty_chart
tagline: Each colour is harder than the last.
inspired_by:
- Difficulty chart obbies (Roblox)
- Only Up style maps (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 24
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 30
round_count: null
round_minutes: null
respawn: instant
end_of_round: Tier badges at each colour.
core_loop:
- action: Clear a stage in the current tier
  reward: Progress
- action: Reach the next colour tier
  reward: A harder tier and a badge
- action: Retry hard stages
  reward: Mastery
objective: Clear every tier.
win_condition: You beat the final tier.
lose_condition: No hard loss; falling sends you back to the last checkpoint.
fail_states:
- Falling
mechanics:
- Difficulty tiers
- Checkpoints
- Precise jumps
building: 'off'
combat: none
movement:
- run
- jump
- sprint
camera: third_person
in_session_progression: Tier reached.
persistent_progression: Tier and badges.
currencies:
- Coins
unlocks:
- Trails
- Skins
leaderboard: persistent
earn_sources:
- Tier completions
spend_sinks:
- Trails and skins
paid_offers: cosmetic
uefn_devices:
- Player Checkpoint
- Damage Volume
- HUD Message
- Accolades
verse_systems:
- Tier save
- Stage counter
scene_graph: false
map_scale: medium
memory_notes: Simple geometry; cheap.
audience: All ages; players who like platforming and beating times
difficulty: hard
session_goal: long
retention_hooks:
- Bragging rights per tier
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A chart of stages from easy to brutal, marked by colour. How far up can you get?

## The loop, minute by minute

- **0:00-30:00**: Steady climb through tiers.

## What makes it fun

- Clear difficulty curve.

## Out of scope

- Shortcuts
