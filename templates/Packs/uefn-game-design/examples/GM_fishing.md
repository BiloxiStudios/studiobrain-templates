---
template_version: '1.0'
template_category: entity
id: fishing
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
name: Fishing Game
family: tycoon_and_simulator
mode: fishing
tagline: Cast. Reel. Catch a legend.
inspired_by:
- Fisch and Fish It! (Roblox)
- Fishing islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 24
team_structure: solo
team_count: null
join_in_progress: true
session_minutes: 25
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; progress saves when the player leaves.
core_loop:
- action: Cast at a fishing spot
  reward: A bite
- action: Play the reel minigame
  reward: A fish
- action: Sell or log fish in a bestiary
  reward: Coins and progress
- action: Buy better rods and travel to new waters
  reward: Rarer fish
objective: Fill the bestiary.
win_condition: Every fish caught.
lose_condition: No hard loss; progress only grows.
fail_states:
- Fish escapes
mechanics:
- Reel minigame
- Fish rarity
- Locations and weather
building: 'off'
combat: none
movement:
- run
- jump
camera: third_person
in_session_progression: Rod quality.
persistent_progression: Bestiary, rods.
currencies:
- Coins
unlocks:
- Rods
- Islands
leaderboard: persistent
earn_sources:
- Selling fish
- Quests
spend_sinks:
- Rods
- Bait
- Boats
paid_offers: convenience
uefn_devices:
- Fishing Zone
- Vending Machine
- Teleporter
- HUD Message
- Day Sequence
verse_systems:
- Reel minigame UI
- Bestiary save
scene_graph: false
map_scale: large
memory_notes: Water areas and fish models; moderate.
audience: Kids and teens; players who like steady progress
difficulty: casual
session_goal: long
retention_hooks:
- Rare fish
- Events
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A relaxed collection game around a reel minigame and a bestiary to fill.

## The loop, minute by minute

- **0:00-25:00**: Cast and reel.

## What makes it fun

- Rare catches.

## Out of scope

- Combat
