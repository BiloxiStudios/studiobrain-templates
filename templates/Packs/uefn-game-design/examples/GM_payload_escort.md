---
template_version: '1.0'
template_category: entity
id: payload_escort
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- competitive_shooter
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Payload Escort
family: competitive_shooter
mode: payload_escort
tagline: Push the cart. Stop the cart.
inspired_by:
- Payload islands (UEFN)
- Payload modes in hero shooters
platforms:
- uefn
- roblox
is_primary: false
players_min: 6
players_max: 12
team_structure: two_teams
team_count: 2
join_in_progress: true
session_minutes: 15
round_count: 2
round_minutes: 7
respawn: timed
end_of_round: Teams swap sides; the team that pushed further wins.
core_loop:
- action: Attackers stand near the payload
  reward: The payload moves
- action: Defenders hold choke points
  reward: Time
- action: Reach checkpoints
  reward: More time on the clock
objective: Push the payload to the end, or stop it.
win_condition: The attacking team delivers it, or pushes further across both halves.
lose_condition: Time runs out or the other team pushes further.
fail_states:
- Payload contested
- Timer runs out
mechanics:
- Moving objective
- Checkpoints add time
building: 'off'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
camera: third_person
in_session_progression: Payload progress.
persistent_progression: Hero or class levels.
currencies:
- XP
unlocks:
- Class skins
leaderboard: persistent
earn_sources:
- Push time
- Eliminations
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Prop Mover
- Capture Area
- Timer
- Team Settings & Inventory
- Player Spawner
- Map Indicator
verse_systems:
- Payload speed by attackers nearby
- Checkpoint time bonus
scene_graph: false
map_scale: medium
memory_notes: A long lane map; cheap.
audience: Teens and adults who play PvP shooters
difficulty: moderate
session_goal: medium
retention_hooks:
- Team roles
- Comeback pushes
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

The attacking team escorts a cart along a track while the defenders hold it back. Checkpoints add time.

## The loop, minute by minute

- **0:00-7:00**: First half push.
- **7:00-15:00**: Sides swap.

## What makes it fun

- Fights always have a place.
- Clear progress.

## Out of scope

- Free roam
