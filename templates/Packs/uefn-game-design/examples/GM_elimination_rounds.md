---
template_version: '1.0'
template_category: entity
id: elimination_rounds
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
name: Elimination Rounds
family: social_and_party
mode: elimination_rounds
tagline: Each round, someone goes home.
inspired_by:
- Fall Guys style rounds (UEFN)
- Musical chairs style games (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 8
players_max: 32
team_structure: free_for_all
team_count: null
join_in_progress: false
session_minutes: 15
round_count: 6
round_minutes: 2
respawn: none
end_of_round: Bottom players out each round until one remains.
core_loop:
- action: Play a challenge round
  reward: Qualify
- action: Bottom players are eliminated
  reward: A smaller field
- action: Win the final
  reward: The crown
objective: Win the final.
win_condition: Crown.
lose_condition: Eliminated.
fail_states:
- Not qualifying
mechanics:
- Qualification
- Knockout
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Rounds survived.
persistent_progression: Crowns.
currencies:
- Coins
unlocks:
- Emotes
- Skins
leaderboard: persistent
earn_sources:
- Crowns
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Round Settings
- Teleporter
- Race Checkpoint
- Timer
- Barrier
verse_systems:
- Qualification cut
scene_graph: false
map_scale: medium
memory_notes: Multiple arenas.
audience: All ages; friend groups and parties
difficulty: casual
session_goal: quick
retention_hooks:
- Crowns
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A knockout show where the field shrinks every round.

## The loop, minute by minute

- **0:00-15:00**: Six rounds.

## What makes it fun

- Underdog wins.

## Out of scope

- Weapons
