---
template_version: '1.0'
template_category: entity
id: reload_battle_royale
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
name: Respawn Battle Royale
family: competitive_shooter
mode: reload_battle_royale
tagline: Your squad keeps coming back until the storm closes.
inspired_by:
- Fortnite Reload (UEFN)
- 1v1v1 Reload islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 12
players_max: 40
team_structure: squads
team_count: 10
join_in_progress: false
session_minutes: 15
round_count: 1
round_minutes: 15
respawn: timed
end_of_round: Respawns turn off in the last circles; the last squad standing wins.
core_loop:
- action: Land and loot fast on a small map
  reward: A loadout within a minute
- action: Fight constantly while eliminated teammates respawn on a timer
  reward: Pressure and more eliminations
- action: Push to stay alive as respawns end
  reward: The final circle
objective: Be the last squad alive after respawns end.
win_condition: Your squad is the last one alive after respawn turns off.
lose_condition: Every member of your squad is out after respawn turns off, or all are down at the same
  moment.
fail_states:
- Whole squad down at once
- Storm damage
mechanics:
- Respawn while a teammate lives
- Small map
- Fast storm
- Loot rarity tiers
building: 'off'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
camera: third_person
in_session_progression: Loot quality and squad size on the field.
persistent_progression: Account XP and win stats.
currencies:
- XP
unlocks:
- Banner icons
leaderboard: persistent
earn_sources:
- Eliminations
- Placement
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Storm Controller
- Player Spawner
- Item Spawner
- Elimination Manager
- Round Settings
- Timer
- HUD Message
verse_systems:
- Respawn gate that closes at a set storm phase
- Squad wipe detection
scene_graph: false
map_scale: medium
memory_notes: A medium map; dense loot props are the main cost.
audience: Teens and adults who play PvP shooters
difficulty: moderate
session_goal: quick
retention_hooks:
- Short matches
- Almost-won comebacks
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A battle royale cut down to a quarter hour. A squad keeps respawning while anyone is alive, so the fights never stop until the last circles turn respawn off.

## The loop, minute by minute

- **0:00-1:00**: Land and grab a loadout.
- **1:00-10:00**: Constant fighting with respawns.
- **10:00-15:00**: Respawn off; last squads fight it out.

## What makes it fun

- Less downtime than a classic battle royale.
- Comebacks are always possible until the end.

## Out of scope

- A full-size map
- Long looting phases
