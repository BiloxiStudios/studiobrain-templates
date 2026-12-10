---
template_version: '1.0'
template_category: entity
id: zombies
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- survival_and_coop
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Zombies
family: survival_and_coop
mode: zombies
tagline: Open the map. Survive the horde.
inspired_by:
- Zombie islands (UEFN)
- Zombie survival (Roblox)
- Round-based zombie modes
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 4
team_structure: co_op
team_count: null
join_in_progress: true
session_minutes: 30
round_count: null
round_minutes: null
respawn: timed
end_of_round: Rounds continue until the team falls.
core_loop:
- action: Survive a round of the horde
  reward: Points
- action: Spend points on doors and weapons
  reward: A bigger map and better guns
- action: Find the map's secret steps
  reward: An ending
objective: Survive and finish the map's secret.
win_condition: Secret ending completed.
lose_condition: All players down.
fail_states:
- Trapped in a corner
mechanics:
- Points per hit
- Doors
- Random weapon box
- Power-ups
building: 'off'
combat: mixed
movement:
- run
- jump
- sprint
- slide
camera: third_person
in_session_progression: Rounds and weapons.
persistent_progression: Best round.
currencies:
- Points
unlocks:
- Maps
leaderboard: persistent
earn_sources:
- Hits
- Eliminations
spend_sinks:
- Doors
- Weapons
- Perks
paid_offers: cosmetic
uefn_devices:
- Creature Spawner
- Vending Machine
- Barrier
- Conditional Button
- Item Spawner
- HUD Message
verse_systems:
- Round director
- Door purchase
- Random box
scene_graph: false
map_scale: medium
memory_notes: Many enemies; cap count and use simple models.
audience: Teens and adults who like co-op against AI
difficulty: hard
session_goal: long
retention_hooks:
- High rounds
- Secrets
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

The round-based horde format. Spend points to open the map and chase the secret ending.

## The loop, minute by minute

- **0:00-30:00**: Rounds grow harder.

## What makes it fun

- Tension.
- Secrets.

## Out of scope

- Story campaign
