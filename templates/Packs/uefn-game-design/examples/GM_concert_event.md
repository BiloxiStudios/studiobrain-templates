---
template_version: '1.0'
template_category: entity
id: concert_event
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
name: Concert Or Event Space
family: roleplay_and_world
mode: concert_event
tagline: The show starts at the top of the hour.
inspired_by:
- Concert events (Fortnite)
- Event spaces (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 100
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 20
round_count: 1
round_minutes: 15
respawn: instant
end_of_round: Show ends; lobby stays open.
core_loop:
- action: Arrive before showtime
  reward: A spot
- action: Watch and emote during the show
  reward: Moments
- action: Collect a show reward
  reward: A cosmetic
objective: Attend the show.
win_condition: Show attended.
lose_condition: No loss.
fail_states:
- None
mechanics:
- Scheduled show
- Crowd emotes
building: 'off'
combat: none
movement:
- run
- jump
- drive
camera: third_person
in_session_progression: None.
persistent_progression: Event rewards.
currencies: []
unlocks:
- Event emotes
leaderboard: none
earn_sources:
- Attendance
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- Cinematic Sequence
- Audio Player
- Crowd Volume
- Timer
- Item Granter
verse_systems:
- Show schedule
scene_graph: false
map_scale: medium
memory_notes: Show VFX.
audience: Kids and teens who like social play and dress-up
difficulty: casual
session_goal: quick
retention_hooks:
- Scheduled shows
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A venue with a scheduled show and a reward for attending.

## The loop, minute by minute

- **0:00-20:00**: Show.

## What makes it fun

- Spectacle.

## Out of scope

- Gameplay
