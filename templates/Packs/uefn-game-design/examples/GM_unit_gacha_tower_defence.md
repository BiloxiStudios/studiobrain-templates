---
template_version: '1.0'
template_category: entity
id: unit_gacha_tower_defence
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
name: Unit Collection Tower Defence
family: survival_and_coop
mode: unit_gacha_tower_defence
tagline: Summon heroes. Build a team. Clear story stages.
inspired_by:
- Anime Pixel Legends
- Anime Adventures and Anime Crusaders X (Roblox)
platforms:
- roblox
- uefn
is_primary: false
players_min: 1
players_max: 4
team_structure: co_op
team_count: null
join_in_progress: true
session_minutes: 30
round_count: null
round_minutes: null
respawn: none
end_of_round: Each stage ends with rewards.
core_loop:
- action: Summon units
  reward: Characters of some rarity
- action: Place units as towers in a stage
  reward: Stage clear
- action: Level and evolve units
  reward: Stronger team
- action: Unlock story, raid and event stages
  reward: New rewards
objective: Clear every stage.
win_condition: Final stage cleared.
lose_condition: Base destroyed.
fail_states:
- Weak team
mechanics:
- Random summons
- Unit traits
- Stages
building: 'off'
combat: none
movement:
- run
- jump
- sprint
- slide
camera: top_down
in_session_progression: Team power.
persistent_progression: Unit collection.
currencies:
- Gems
- Gold
unlocks:
- Units
- Stages
leaderboard: persistent
earn_sources:
- Stages
- Events
spend_sinks:
- Summons
- Upgrades
paid_offers: content
uefn_devices:
- Creature Spawner
- Button
- HUD Message
- Teleporter
verse_systems:
- Summon tables
- Unit levels
- Stage select
scene_graph: true
map_scale: medium
memory_notes: Many character models; budget the visible roster.
audience: Teens and adults who like co-op against AI
difficulty: moderate
session_goal: long
retention_hooks:
- Banners
- Events
- Updates
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Tower defence where towers are collectible characters, the top Roblox genre in late 2026.

## The loop, minute by minute

- **0:00-30:00**: Stages and summons.

## What makes it fun

- Collection and builds.

## Out of scope

- Paid random items for minors without odds disclosed
