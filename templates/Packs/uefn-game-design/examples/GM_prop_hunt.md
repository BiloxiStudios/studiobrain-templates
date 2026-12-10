---
template_version: '1.0'
template_category: entity
id: prop_hunt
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
name: Prop Hunt
family: social_and_party
mode: prop_hunt
tagline: Become a chair. Don't move.
inspired_by:
- Prop Hunt islands (UEFN)
- Prop hunt (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 16
team_structure: one_versus_many
team_count: 2
join_in_progress: false
session_minutes: 15
round_count: 4
round_minutes: 3.5
respawn: none
end_of_round: Hiders win if any survive; roles swap.
core_loop:
- action: Hiders pick a prop disguise
  reward: A hiding spot
- action: Seekers search after a head start
  reward: Eliminations
- action: Survive the timer or find everyone
  reward: The round
objective: Survive as a prop or find every prop.
win_condition: Your side wins the round.
lose_condition: Your side fails.
fail_states:
- Caught moving
mechanics:
- Prop disguise
- Taunts
- Head start
building: 'off'
combat: ranged
movement:
- run
- jump
camera: third_person
in_session_progression: Round score.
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
- Prop-o-Matic Manager
- Team Settings & Inventory
- Timer
- Round Settings
- HUD Message
verse_systems:
- Taunt timer
scene_graph: false
map_scale: small
memory_notes: Many distinct props; that is the game.
audience: All ages; friend groups and parties
difficulty: casual
session_goal: quick
retention_hooks:
- Laughs
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

The classic. Hiders become props; seekers shoot anything suspicious.

## The loop, minute by minute

- **0:00-15:00**: Four rounds.

## What makes it fun

- Hilarious hiding.

## Out of scope

- Building
