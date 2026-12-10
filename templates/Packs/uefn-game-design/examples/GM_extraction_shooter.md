---
template_version: '1.0'
template_category: entity
id: extraction_shooter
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
name: Extraction Shooter
family: competitive_shooter
mode: extraction_shooter
tagline: Get in. Get loot. Get out alive.
inspired_by:
- Extraction islands (UEFN)
- Extraction shooters on Roblox
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 24
team_structure: squads
team_count: 6
join_in_progress: false
session_minutes: 20
round_count: 1
round_minutes: 20
respawn: none
end_of_round: Players who reached an exit keep their loot.
core_loop:
- action: Enter with gear you choose to risk
  reward: A starting loadout
- action: Loot rooms and fight AI or players
  reward: Valuable items
- action: Reach an extraction point before the timer
  reward: Keep the loot
- action: Sell or equip loot between raids
  reward: Better gear
objective: Extract with valuable loot.
win_condition: You reach an exit alive.
lose_condition: You are eliminated and lose what you carried.
fail_states:
- Eliminated
- Timer runs out inside
mechanics:
- Gear at risk
- Extraction points
- AI guards
building: 'off'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
camera: third_person
in_session_progression: Backpack value.
persistent_progression: Stash of items and money between raids.
currencies:
- Cash
unlocks:
- Stash space
- Traders
leaderboard: persistent
earn_sources:
- Selling extracted loot
spend_sinks:
- Gear
- Stash upgrades
paid_offers: cosmetic
uefn_devices:
- Guard Spawner
- Item Spawner
- Timer
- Teleporter
- Vending Machine
- Map Indicator
verse_systems:
- Persistent stash (persistable weak_map)
- Extraction gate
- Loot value
scene_graph: false
map_scale: large
memory_notes: AI guards and many lootable interiors; cap concurrent guards.
audience: Teens and adults who play PvP shooters
difficulty: hard
session_goal: medium
retention_hooks:
- Building a stash
- High-stakes raids
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Bring gear in, find better gear, and leave alive. What you carry out is yours; what you lose is gone.

## The loop, minute by minute

- **0:00-5:00**: Loot near the spawn.
- **5:00-15:00**: Move to high-value areas and fight.
- **15:00-20:00**: Race to an exit.

## What makes it fun

- Real stakes.
- Stories about narrow escapes.

## Out of scope

- Full survival needs such as hunger
