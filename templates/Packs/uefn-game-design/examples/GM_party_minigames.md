---
template_version: '1.0'
template_category: entity
id: party_minigames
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
name: Party Minigames
family: social_and_party
mode: party_minigames
tagline: A new minigame every round.
inspired_by:
- Party game islands (UEFN)
- Epic Minigames (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 2
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: false
session_minutes: 15
round_count: 10
round_minutes: 1.2
respawn: none
end_of_round: Points per minigame; overall winner at the end.
core_loop:
- action: Play a random minigame
  reward: Points
- action: Check the scoreboard
  reward: Rivalry
- action: Win the final
  reward: The crown
objective: Most points.
win_condition: Top score after all minigames.
lose_condition: Lower score.
fail_states:
- Losing minigames
mechanics:
- Minigame rotation
- Points
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Points.
persistent_progression: Wins and coins.
currencies:
- Coins
unlocks:
- Emotes
- Skins
leaderboard: session
earn_sources:
- Wins
- Participation
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Round Settings
- Teleporter
- Score Manager
- Timer
- HUD Message
- Barrier
verse_systems:
- Minigame rotation director
scene_graph: false
map_scale: medium
memory_notes: Many small arenas; keep each light.
audience: All ages; friend groups and parties
difficulty: casual
session_goal: quick
retention_hooks:
- Variety
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A playlist of tiny games. Nobody is great at all of them.

## The loop, minute by minute

- **0:00-15:00**: Ten minigames.

## What makes it fun

- Variety.
- Anyone can win.

## Out of scope

- Long games
