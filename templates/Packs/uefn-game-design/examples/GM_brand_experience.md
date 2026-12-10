---
template_version: '1.0'
template_category: entity
id: brand_experience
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
name: Brand Experience
family: creative_and_brand
mode: brand_experience
tagline: Play with the brand.
inspired_by:
- Brand islands (UEFN)
- Brand experiences (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 50
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 15
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds.
core_loop:
- action: Arrive at a branded hub
  reward: Intro
- action: Play branded minigames
  reward: Rewards
- action: Collect a branded cosmetic
  reward: A reward
objective: Experience the brand.
win_condition: Reward collected.
lose_condition: No loss.
fail_states:
- None
mechanics:
- Minigames
- Rewards
building: 'off'
combat: none
movement:
- run
- jump
- fly
camera: third_person
in_session_progression: Activities done.
persistent_progression: Rewards.
currencies: []
unlocks:
- Cosmetics
leaderboard: none
earn_sources:
- Activities
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- Teleporter
- Item Granter
- Billboard
- HUD Message
verse_systems:
- Activity tracking
scene_graph: false
map_scale: medium
memory_notes: Branded assets.
audience: All ages; builders and visitors
difficulty: casual
session_goal: quick
retention_hooks:
- Limited rewards
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A short, polished set of activities built around a brand.

## The loop, minute by minute

- **0:00-15:00**: Activities.

## What makes it fun

- Polish.

## Out of scope

- Ads that break platform rules
