---
template_version: '1.0'
template_category: entity
id: trivia
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- social_and_party
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Trivia Show
family: social_and_party
mode: trivia
tagline: Pick the right answer. Stand on it.
inspired_by:
- Trivia islands (UEFN)
- Trivia games (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 24
team_structure: free_for_all
team_count: null
join_in_progress: false
session_minutes: 10
round_count: 15
round_minutes: 0.5
respawn: instant
end_of_round: Points per correct answer.
core_loop:
- action: Read the question
  reward: A choice
- action: Run to the answer platform
  reward: Points if right
- action: Lead the board
  reward: The win
objective: Most correct answers.
win_condition: Top score.
lose_condition: Lower.
fail_states:
- Wrong answer
mechanics:
- Question bank
- Answer zones
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Score.
persistent_progression: Wins.
currencies:
- Coins
unlocks:
- Emotes
- Skins
leaderboard: session
earn_sources:
- Correct answers
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Capture Area
- Billboard
- Timer
- Score Manager
- HUD Message
verse_systems:
- Question bank
- Answer checks
scene_graph: false
map_scale: small
memory_notes: Cheap.
audience: All ages; learning
difficulty: casual
session_goal: quick
retention_hooks:
- Topics
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A quiz show you play with your feet.

## The loop, minute by minute

- **0:00-10:00**: Fifteen questions.

## What makes it fun

- Knowledge.

## Out of scope

- Typing answers
