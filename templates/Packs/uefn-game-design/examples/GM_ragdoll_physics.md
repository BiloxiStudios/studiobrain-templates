---
template_version: '1.0'
template_category: entity
id: ragdoll_physics
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- sports_and_physics
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Ragdoll Physics Playground
family: sports_and_physics
mode: ragdoll_physics
tagline: Flop, fly and fall for points.
inspired_by:
- Hyper Realistic Ragdoll (Roblox)
- Ragdoll islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 24
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 15
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds.
core_loop:
- action: Launch or fall
  reward: Ragdoll
- action: Hit things for damage points
  reward: Points
- action: Spend points on launchers
  reward: Bigger chaos
objective: Score big falls.
win_condition: Personal records.
lose_condition: No loss.
fail_states:
- None
mechanics:
- Ragdoll
- Damage points
building: 'off'
combat: none
movement:
- run
- jump
- dive
camera: third_person
in_session_progression: Points.
persistent_progression: Launchers.
currencies:
- Coins
unlocks:
- Skins
- Celebrations
leaderboard: persistent
earn_sources:
- Falls
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Launch Pad
- Bouncer
- HUD Message
verse_systems:
- Physics scoring
scene_graph: false
map_scale: medium
memory_notes: Physics.
audience: All ages; sports fans and friend groups
difficulty: casual
session_goal: quick
retention_hooks:
- Funny falls
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Physics comedy. Score points for spectacular falls.

## The loop, minute by minute

- **0:00-15:00**: Falls.

## What makes it fun

- Slapstick.

## Out of scope

- Gore
