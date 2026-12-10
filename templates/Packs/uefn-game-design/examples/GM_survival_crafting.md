---
template_version: '1.0'
template_category: entity
id: survival_crafting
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
name: Survival Crafting
family: survival_and_coop
mode: survival_crafting
tagline: Gather. Craft. Build a home. Survive.
inspired_by:
- LEGO Fortnite (UEFN)
- Survival crafting (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 8
team_structure: co_op
team_count: null
join_in_progress: true
session_minutes: 45
round_count: null
round_minutes: null
respawn: timed
end_of_round: Persistent world; save on exit.
core_loop:
- action: Gather wood and stone
  reward: Resources
- action: Craft tools and shelter
  reward: Survival
- action: Explore and fight
  reward: Rare materials
- action: Upgrade the base
  reward: A safer home
objective: Thrive in the world.
win_condition: Final tier of crafting.
lose_condition: Death drops items.
fail_states:
- Hunger
- Night monsters
mechanics:
- Gathering
- Crafting
- Base building
building: 'on'
combat: mixed
movement:
- run
- jump
- sprint
- slide
camera: third_person
in_session_progression: Tool tier.
persistent_progression: World and inventory.
currencies: []
unlocks:
- Recipes
leaderboard: persistent
earn_sources:
- Gathering
spend_sinks:
- Crafting
paid_offers: cosmetic
uefn_devices:
- Item Spawner
- Creature Spawner
- Day Sequence
verse_systems:
- Crafting recipes
- Persistent world save
scene_graph: true
map_scale: open_world
memory_notes: Big world; streaming and cap built pieces.
audience: Teens and adults who like co-op against AI
difficulty: moderate
session_goal: long
retention_hooks:
- Building a home
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Gather, craft and build in a world that saves.

## The loop, minute by minute

- **0:00-45:00**: Gather, craft, build.

## What makes it fun

- Ownership.

## Out of scope

- PvP
