---
template_version: '1.0'
template_category: entity
id: team_murder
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
name: Murderers Vs Sheriffs
family: social_and_party
mode: team_murder
tagline: Knives against guns. Two teams.
inspired_by:
- Murderers VS Sheriffs (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 16
team_structure: two_teams
team_count: 2
join_in_progress: false
session_minutes: 10
round_count: 7
round_minutes: 1
respawn: none
end_of_round: First team to four rounds.
core_loop:
- action: Pick your side's weapon
  reward: A knife or a gun
- action: Eliminate the other team
  reward: The round
- action: Win four rounds
  reward: The match
objective: Win four rounds.
win_condition: Four rounds won.
lose_condition: Other team wins four.
fail_states:
- Eliminated
mechanics:
- Asymmetric weapons
- Rounds
building: 'off'
combat: mixed
movement:
- run
- jump
camera: third_person
in_session_progression: Round score.
persistent_progression: Skins.
currencies:
- Coins
unlocks:
- Knife skins
- Gun skins
leaderboard: session
earn_sources:
- Wins
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Team Settings & Inventory
- Item Granter
- Round Settings
- Elimination Manager
verse_systems:
- Side swap
scene_graph: false
map_scale: small
memory_notes: Cheap.
audience: All ages; friend groups and parties
difficulty: casual
session_goal: quick
retention_hooks:
- Skins
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A faster team version of murder mystery.

## The loop, minute by minute

- **0:00-10:00**: Rounds.

## What makes it fun

- Fast.

## Out of scope

- Hidden roles
