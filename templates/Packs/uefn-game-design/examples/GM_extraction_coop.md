---
template_version: '1.0'
template_category: entity
id: extraction_coop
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
name: Co-op Extraction
family: survival_and_coop
mode: extraction_coop
tagline: Grab the objective. Call the drop ship. Hold.
inspired_by:
- Co-op extraction islands (UEFN)
- PvE extraction (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 4
team_structure: co_op
team_count: null
join_in_progress: true
session_minutes: 20
round_count: 1
round_minutes: 20
respawn: timed
end_of_round: Extraction or wipe.
core_loop:
- action: Complete objectives
  reward: Samples
- action: Fight enemy patrols
  reward: Survival
- action: Call extraction and hold
  reward: Keep samples
objective: Extract with objectives done.
win_condition: Extracted.
lose_condition: Wiped.
fail_states:
- Wiped
mechanics:
- Objectives
- Extraction hold
building: 'off'
combat: mixed
movement:
- run
- jump
- sprint
- slide
camera: third_person
in_session_progression: Samples.
persistent_progression: Upgrades.
currencies:
- Samples
unlocks:
- Stratagems
leaderboard: persistent
earn_sources:
- Samples
spend_sinks:
- Upgrades
paid_offers: cosmetic
uefn_devices:
- Guard Spawner
- Capture Area
- Timer
- Map Indicator
verse_systems:
- Objective generator
scene_graph: false
map_scale: large
memory_notes: Patrol counts.
audience: Teens and adults who like co-op against AI
difficulty: hard
session_goal: medium
retention_hooks:
- Upgrades
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A co-op mission ending in a tense hold for extraction.

## The loop, minute by minute

- **0:00-20:00**: Mission.

## What makes it fun

- Team chaos.

## Out of scope

- PvP
