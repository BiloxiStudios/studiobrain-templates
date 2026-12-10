---
template_version: '1.0'
template_category: entity
id: steal_base_raid
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- collect_and_raid
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Collect And Steal
family: collect_and_raid
mode: steal_base_raid
tagline: Buy them. Guard them. Steal theirs.
inspired_by:
- STEAL THE BRAINROT (UEFN)
- Steal a Brainrot and Steal An Egg (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 30
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; collection saves.
core_loop:
- action: Buy characters as they walk past on a conveyor
  reward: Collectibles that earn money each second
- action: Place them in your base and lock the door
  reward: Income
- action: Run into other bases while their lock is down and carry one out
  reward: A stolen collectible
- action: Defend your own base
  reward: Keep your income
objective: Own the most valuable collection.
win_condition: The rarest collectibles in your base.
lose_condition: Someone steals your best collectible.
fail_states:
- Hit while carrying
- Locked out
mechanics:
- Conveyor shop
- Base lock timer
- Carry and steal
- Rarity
building: 'off'
combat: melee
movement:
- run
- jump
- sprint
camera: third_person
in_session_progression: Income per second.
persistent_progression: Collection and cash.
currencies:
- Cash
unlocks:
- Base floors
- Lock upgrades
leaderboard: persistent
earn_sources:
- Passive income from collectibles
spend_sinks:
- Collectibles
- Lock time
- Base upgrades
paid_offers: convenience
uefn_devices:
- Prop Mover
- Button
- Barrier
- Timer
- HUD Message
- Vending Machine
- Player Reference
verse_systems:
- Conveyor spawner with weighted rarity
- Carry state
- Base ownership
- Lock timer
- Persisted collection
scene_graph: false
map_scale: medium
memory_notes: Many collectible models walking and sitting in bases; cap per base.
audience: Kids and teens who like collecting and light PvP
difficulty: moderate
session_goal: medium
retention_hooks:
- Revenge steals
- Rare spawns
- Offline income
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

In December 2026 this was the most played format on both UEFN and Roblox. Buy money-making collectibles, guard your base, and steal from others when their lock is down.

## The loop, minute by minute

- **0:00-5:00**: Buy first collectibles and lock the base.
- **5:00-30:00**: Steal runs, defence and rare spawn rushes.

## What makes it fun

- Social risk and revenge.
- Rare spawns everyone races for.

## Out of scope

- Weapons beyond a simple bat or slap
