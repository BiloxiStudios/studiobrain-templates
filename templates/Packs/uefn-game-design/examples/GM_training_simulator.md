---
template_version: '1.0'
template_category: entity
id: training_simulator
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- tycoon_and_simulator
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Training Simulator
family: tycoon_and_simulator
mode: training_simulator
tagline: Train. Get stronger. Beat the boss.
inspired_by:
- Weight lifting simulators (Roblox)
- Strongman simulators (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 24
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 25
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; progress saves when the player leaves.
core_loop:
- action: Use training equipment
  reward: Strength
- action: Fight NPCs or players at your level
  reward: Rewards
- action: Unlock heavier equipment
  reward: Faster training
objective: Reach the top strength tier.
win_condition: Final boss beaten.
lose_condition: No hard loss; progress only grows.
fail_states:
- Losing a fight
mechanics:
- Stat training
- Tiered equipment
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Strength stat.
persistent_progression: Stats.
currencies:
- Strength
- Coins
unlocks:
- Gyms
- Equipment
leaderboard: persistent
earn_sources:
- Training reps
- Fights
spend_sinks:
- Equipment
- Boosts
paid_offers: convenience
uefn_devices:
- Button
- NPC Spawner
- HUD Message
- Teleporter
verse_systems:
- Stat system
- Persisted stats
scene_graph: false
map_scale: medium
memory_notes: Moderate.
audience: Kids and teens; players who like steady progress
difficulty: casual
session_goal: long
retention_hooks:
- Visible stat growth
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Train to raise a stat, then prove it against bigger opponents.

## The loop, minute by minute

- **0:00-25:00**: Train and fight.

## What makes it fun

- Clear goal.

## Out of scope

- Skill combat
