---
template_version: '1.0'
template_category: entity
id: school_and_job_roleplay
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- roleplay_and_world
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: School And Job Roleplay
family: roleplay_and_world
mode: school_and_job_roleplay
tagline: Go to class. Get a job. Make friends.
inspired_by:
- School roleplays and Roburbia (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 32
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 30
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; free play.
core_loop:
- action: Pick a role such as student or teacher
  reward: A role
- action: Follow a schedule of classes or shifts
  reward: Social scenes
- action: Earn small rewards for activities
  reward: Unlocks
objective: Enjoy the routine with others.
win_condition: Player-made.
lose_condition: No loss.
fail_states:
- None
mechanics:
- Schedule bell
- Roles
building: 'off'
combat: none
movement:
- run
- jump
- drive
camera: third_person
in_session_progression: Activities done.
persistent_progression: Outfits.
currencies:
- Coins
unlocks:
- Outfits
leaderboard: none
earn_sources:
- Activities
spend_sinks:
- Outfits
paid_offers: cosmetic
uefn_devices:
- Timer
- Class Selector
- Teleporter
- HUD Message
verse_systems:
- Schedule system
scene_graph: false
map_scale: medium
memory_notes: Interiors.
audience: Kids and teens who like social play and dress-up
difficulty: casual
session_goal: long
retention_hooks:
- Routine
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A structured roleplay with a timetable.

## The loop, minute by minute

- **0:00-30:00**: Classes and breaks.

## What makes it fun

- Familiar settings.

## Out of scope

- Combat
