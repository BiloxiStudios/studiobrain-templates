---
template_version: '1.0'
template_category: entity
id: rng_roller
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- tycoon_and_simulator
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: RNG Roller
family: tycoon_and_simulator
mode: rng_roller
tagline: Roll. Pray. Show off a one in a million.
inspired_by:
- Sol's RNG (Roblox)
- RNG islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 24
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 30
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; progress saves when the player leaves.
core_loop:
- action: Roll for a random aura
  reward: An aura of some rarity
- action: Equip the rarest one
  reward: Status
- action: Use luck boosts and gear
  reward: Better odds
objective: Roll the rarest auras.
win_condition: A target rarity rolled.
lose_condition: No hard loss; progress only grows.
fail_states:
- None
mechanics:
- Rarity odds
- Luck multipliers
- Biome events
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Luck.
persistent_progression: Aura collection.
currencies:
- Rolls
- Coins
unlocks:
- Gauntlets
- Luck items
leaderboard: persistent
earn_sources:
- Time played
- Quests
spend_sinks:
- Luck potions
paid_offers: convenience
uefn_devices:
- Button
- HUD Message
- Day Sequence
verse_systems:
- Weighted rolls
- Global announcements for rare rolls
scene_graph: false
map_scale: small
memory_notes: Aura VFX; budget the rarest effects.
audience: Kids and teens; players who like steady progress
difficulty: casual
session_goal: long
retention_hooks:
- Rare roll announcements
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Every roll can be a rare one. Collect auras and show the rarest.

## The loop, minute by minute

- **0:00-30:00**: Roll and collect.

## What makes it fun

- Lottery thrill.

## Out of scope

- Paid rolls for minors
