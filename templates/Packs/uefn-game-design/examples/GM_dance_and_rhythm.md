---
template_version: '1.0'
template_category: entity
id: dance_and_rhythm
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
name: Dance And Rhythm
family: roleplay_and_world
mode: dance_and_rhythm
tagline: Hit the notes. Keep the streak.
inspired_by:
- Fortnite Festival (UEFN)
- Rhythm games (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 4
team_structure: free_for_all
team_count: null
join_in_progress: false
session_minutes: 15
round_count: 4
round_minutes: 3.5
respawn: instant
end_of_round: Score per song.
core_loop:
- action: Pick a song
  reward: A chart
- action: Hit notes in time
  reward: Score and streak
- action: Beat your score
  reward: Stars
objective: Top score.
win_condition: Five stars.
lose_condition: Failing a song.
fail_states:
- Missed notes
mechanics:
- Note charts
- Streak
building: 'off'
combat: none
movement:
- run
- jump
- drive
camera: third_person
in_session_progression: Score.
persistent_progression: Stars.
currencies: []
unlocks:
- Songs
leaderboard: persistent
earn_sources:
- Stars
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- Patchwork devices
- Audio Player
- Input Trigger
- HUD Message
verse_systems:
- Note chart timing
scene_graph: false
map_scale: arena
memory_notes: Audio.
audience: Kids and teens who like social play and dress-up
difficulty: moderate
session_goal: quick
retention_hooks:
- Songs
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Play along with songs and chase five stars.

## The loop, minute by minute

- **0:00-15:00**: Songs.

## What makes it fun

- Music.

## Out of scope

- Licensed music the creator has no rights to
