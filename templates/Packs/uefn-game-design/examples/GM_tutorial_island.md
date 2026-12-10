---
template_version: '1.0'
template_category: entity
id: tutorial_island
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
name: Tutorial Island
family: creative_and_brand
mode: tutorial_island
tagline: Learn it step by step.
inspired_by:
- Tutorial islands (UEFN)
- Learn-to-code islands
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 20
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds.
core_loop:
- action: Read a step
  reward: A goal
- action: Do it
  reward: Progress
- action: Pass a check
  reward: Next lesson
objective: Finish lessons.
win_condition: All lessons.
lose_condition: No loss.
fail_states:
- None
mechanics:
- Steps
- Checks
building: 'off'
combat: none
movement:
- run
- jump
- fly
camera: third_person
in_session_progression: Lesson.
persistent_progression: Lessons done.
currencies: []
unlocks:
- Lessons
leaderboard: none
earn_sources:
- Lessons
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- Popup Dialog
- Trigger
- HUD Message
- Tracker
verse_systems:
- Lesson state
scene_graph: false
map_scale: small
memory_notes: Cheap.
audience: New players and learners
difficulty: casual
session_goal: medium
retention_hooks:
- Badges
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A guided island that teaches one thing at a time.

## The loop, minute by minute

- **0:00-20:00**: Lessons.

## What makes it fun

- Learning.

## Out of scope

- Competition
