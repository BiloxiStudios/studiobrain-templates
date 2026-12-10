---
template_version: '1.0'
template_category: entity
id: raid_boss
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- survival_and_coop
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Raid
family: survival_and_coop
mode: raid_boss
tagline: Eight players. One giant boss. Learn the mechanics.
inspired_by:
- MMO raids
- Raid islands (UEFN)
- Raids in Blox Fruits (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 8
team_structure: co_op
team_count: null
join_in_progress: true
session_minutes: 20
round_count: 1
round_minutes: 15
respawn: limited_lives
end_of_round: Loot after the kill.
core_loop:
- action: Assign roles
  reward: A plan
- action: Fight through boss phases
  reward: Progress
- action: Kill the boss
  reward: Rare loot
objective: Beat the raid boss.
win_condition: Boss defeated.
lose_condition: Wipe.
fail_states:
- Missed mechanics
mechanics:
- Roles
- Phases
- Mechanics
building: 'off'
combat: mixed
movement:
- run
- jump
- sprint
- slide
camera: third_person
in_session_progression: Phase.
persistent_progression: Raid loot.
currencies:
- Raid tokens
unlocks:
- Raid gear
leaderboard: persistent
earn_sources:
- Kills
spend_sinks:
- Gear
paid_offers: cosmetic
uefn_devices:
- Guard Spawner
- HUD Message
- Class Selector
verse_systems:
- Boss mechanics
scene_graph: false
map_scale: arena
memory_notes: Boss VFX.
audience: Teens and adults who like co-op against AI
difficulty: expert
session_goal: medium
retention_hooks:
- Rare drops
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A big co-op fight with mechanics everyone must learn.

## The loop, minute by minute

- **0:00-20:00**: The raid.

## What makes it fun

- Team mastery.

## Out of scope

- Solo play
