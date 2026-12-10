---
template_version: '1.0'
template_category: entity
id: pillars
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
name: Pillars
family: social_and_party
mode: pillars
tagline: Stand on your pillar. Random items rain down. Knock everyone off.
inspired_by:
- PILLARS and PILLARS (DUO) (UEFN)
- Pillar battles (Minecraft servers)
platforms:
- uefn
- roblox
is_primary: false
players_min: 2
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: false
session_minutes: 6
round_count: 1
round_minutes: 5
respawn: none
end_of_round: Last player standing wins; rotate to a new map.
core_loop:
- action: Start alone on a tall pillar
  reward: Safe position
- action: Receive a random item every few seconds
  reward: Tools and weapons
- action: Build bridges or attack others
  reward: Eliminations
- action: Survive to the end
  reward: The win
objective: Be the last one standing.
win_condition: Last alive.
lose_condition: Eliminated or fall.
fail_states:
- Falling
- Rising lava
mechanics:
- Random item timer
- Pillar spawns
- Void
building: limited
combat: mixed
movement:
- run
- jump
camera: third_person
in_session_progression: Items received.
persistent_progression: Wins and XP.
currencies:
- Coins
unlocks:
- Emotes
- Skins
leaderboard: persistent
earn_sources:
- Wins
- Eliminations
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Item Granter
- Timer
- Damage Volume
- Player Spawner
- Elimination Manager
- Round Settings
verse_systems:
- Random item interval
- Map rotation
scene_graph: false
map_scale: arena
memory_notes: Tiny maps; cheap.
audience: All ages; friend groups and parties
difficulty: casual
session_goal: quick
retention_hooks:
- Short games
- Funny items
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

One of the most played UEFN islands in December 2026. Everyone starts on a pillar and gets random items. Last one standing wins.

## The loop, minute by minute

- **0:00-5:00**: Items arrive; chaos builds.

## What makes it fun

- Surprise items.
- Short rounds.

## Out of scope

- Loadouts
