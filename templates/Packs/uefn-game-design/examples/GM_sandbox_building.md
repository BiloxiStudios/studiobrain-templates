---
template_version: '1.0'
template_category: entity
id: sandbox_building
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- creative_and_brand
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Sandbox Building
family: creative_and_brand
mode: sandbox_building
tagline: Build anything. Show it off.
inspired_by:
- Free build islands (UEFN)
- Build a Boat for Treasure and sandbox games (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 40
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds.
core_loop:
- action: Claim a plot
  reward: Space
- action: Build with parts
  reward: A creation
- action: Share or test it
  reward: Likes
objective: Build.
win_condition: Player-made.
lose_condition: No loss.
fail_states:
- None
mechanics:
- Free building
- Plots
- Save slots
building: 'on'
combat: none
movement:
- run
- jump
- fly
camera: third_person
in_session_progression: Creation.
persistent_progression: Saved builds.
currencies: []
unlocks:
- Parts
leaderboard: none
earn_sources:
- Likes
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- Barrier
- Teleporter
- HUD Message
verse_systems:
- Build save
scene_graph: true
map_scale: medium
memory_notes: Player builds; cap pieces per plot.
audience: All ages; builders and visitors
difficulty: casual
session_goal: long
retention_hooks:
- Sharing
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A creative space with plots and a way to share builds.

## The loop, minute by minute

- **0:00-40:00**: Building.

## What makes it fun

- Creativity.

## Out of scope

- Scoring
