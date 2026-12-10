---
template_version: '1.0'
template_category: entity
id: tag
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
name: Tag
family: social_and_party
mode: tag
tagline: You're it.
inspired_by:
- Tag games (Roblox)
- Tag islands (UEFN)
- untitled monkey game (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 3
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: false
session_minutes: 8
round_count: 4
round_minutes: 2
respawn: none
end_of_round: Whoever is it when time ends loses the round.
core_loop:
- action: Run from whoever is it
  reward: Survival
- action: If you are it, tag someone
  reward: You are safe
- action: Avoid being it at the buzzer
  reward: Points
objective: Not be it at the end.
win_condition: Most points.
lose_condition: Fewest.
fail_states:
- Being it at time
mechanics:
- Tag passing
- Movement abilities
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Points.
persistent_progression: Wins.
currencies:
- Coins
unlocks:
- Emotes
- Skins
leaderboard: session
earn_sources:
- Rounds
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Trigger
- Timer
- Movement Modulator
- HUD Message
verse_systems:
- Tag pass logic
- Tag cooldown
scene_graph: false
map_scale: small
memory_notes: Cheap.
audience: All ages; friend groups and parties
difficulty: casual
session_goal: quick
retention_hooks:
- Movement tricks
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Tag with good movement. Easy to start, deep to master.

## The loop, minute by minute

- **0:00-8:00**: Four rounds.

## What makes it fun

- Chase.

## Out of scope

- Weapons
