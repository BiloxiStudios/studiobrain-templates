---
template_version: '1.0'
template_category: entity
id: gun_game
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
name: Gun Game
family: competitive_shooter
mode: gun_game
tagline: Every elimination swaps your gun. First through the list wins.
inspired_by:
- 1V1 WITH EVERY GUN (UEFN)
- Gun game arenas (UEFN)
- Gun Game modes (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 2
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 8
round_count: 1
round_minutes: 8
respawn: instant
end_of_round: The first player to score with the last weapon wins.
core_loop:
- action: Start with the first weapon in the list
  reward: A known weapon
- action: Eliminate a player
  reward: The next weapon in the list
- action: Reach the final weapon and score with it
  reward: The win
objective: Get an elimination with every weapon in order.
win_condition: Score an elimination with the final weapon.
lose_condition: Someone else does it first.
fail_states:
- Being eliminated by a melee hit can set you back a weapon
mechanics:
- Weapon ladder
- Demotion on melee elimination
building: 'off'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
camera: third_person
in_session_progression: Your position on the weapon ladder.
persistent_progression: Wins and fastest ladder times.
currencies:
- XP
unlocks:
- Weapon wraps
leaderboard: persistent
earn_sources:
- Eliminations
- Wins
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Item Granter
- Elimination Manager
- Player Spawner
- Score Manager
- HUD Message
verse_systems:
- Weapon ladder state per player
- Demotion on melee elimination
scene_graph: false
map_scale: arena
memory_notes: Small arena; cheap.
audience: Teens and adults who play PvP shooters
difficulty: moderate
session_goal: quick
retention_hooks:
- Mastering every weapon
- Fast rematch
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A weapon ladder race. Each elimination hands you the next gun, so every player must be good with all of them.

## The loop, minute by minute

- **0:00-6:00**: Players climb the weapon ladder.
- **6:00-8:00**: Leaders reach the last weapons and get hunted.

## What makes it fun

- Constant weapon variety.
- Comebacks through demotion.

## Out of scope

- Loot
- Teams
