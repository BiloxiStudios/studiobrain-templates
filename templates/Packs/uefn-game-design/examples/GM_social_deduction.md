---
template_version: '1.0'
template_category: entity
id: social_deduction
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
name: Social Deduction
family: social_and_party
mode: social_deduction
tagline: Do tasks. Find the imposter. Vote.
inspired_by:
- Imposters mode (Fortnite)
- Social deduction (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 10
team_structure: one_versus_many
team_count: 2
join_in_progress: false
session_minutes: 15
round_count: 1
round_minutes: 15
respawn: none
end_of_round: Crew wins on tasks or votes; imposters win on eliminations.
core_loop:
- action: Do tasks around the map
  reward: Task progress
- action: Report and discuss
  reward: A vote
- action: Vote someone out
  reward: A step to the win
objective: Complete tasks or find imposters; or as imposter, avoid detection.
win_condition: Your side's condition.
lose_condition: The other side's condition.
fail_states:
- Wrong vote
mechanics:
- Hidden roles
- Meetings
- Voting
- Tasks
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Task bar.
persistent_progression: Wins per role.
currencies:
- Coins
unlocks:
- Emotes
- Skins
leaderboard: session
earn_sources:
- Wins
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Button
- Conditional Button
- Team Settings & Inventory
- Popup Dialog
- Timer
verse_systems:
- Meeting and voting UI
- Task tracker
scene_graph: false
map_scale: medium
memory_notes: Cheap.
audience: All ages; friend groups and parties
difficulty: casual
session_goal: medium
retention_hooks:
- Social play
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Tasks, meetings and lies.

## The loop, minute by minute

- **0:00-15:00**: Tasks and meetings.

## What makes it fun

- Lying to friends.

## Out of scope

- Voice-only rules
