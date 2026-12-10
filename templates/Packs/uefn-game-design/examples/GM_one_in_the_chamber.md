---
template_version: '1.0'
template_category: entity
id: one_in_the_chamber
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
name: One In The Chamber
family: competitive_shooter
mode: one_in_the_chamber
tagline: One bullet. Three lives. Make it count.
inspired_by:
- One in the chamber modes (UEFN)
- Pistol arenas (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 8
round_count: 1
round_minutes: 8
respawn: limited_lives
end_of_round: The last player with lives left wins.
core_loop:
- action: Spawn with one bullet and a melee weapon
  reward: A one-shot weapon
- action: Hit someone with the bullet or melee them
  reward: An elimination and a new bullet
- action: Survive until others run out of lives
  reward: The win
objective: Be the last player with lives left.
win_condition: All other players are out of lives.
lose_condition: You lose your last life.
fail_states:
- Missing your only shot
mechanics:
- One-shot pistol
- Bullet on elimination
- Limited lives
building: 'off'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
camera: third_person
in_session_progression: Lives left and bullets held.
persistent_progression: Wins and accuracy.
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
- Round Settings
- HUD Message
verse_systems:
- Ammo grant on elimination
- Lives counter
scene_graph: false
map_scale: arena
memory_notes: Small arena; cheap.
audience: Teens and adults who play PvP shooters
difficulty: moderate
session_goal: quick
retention_hooks:
- Tense duels
- Accuracy stats
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Each player carries one bullet and three lives. A hit is an elimination and gives the bullet back, so patience beats spraying.

## The loop, minute by minute

- **0:00-6:00**: Players stalk each other and trade melee fights.
- **6:00-8:00**: The last few players duel for the win.

## What makes it fun

- Every shot is a decision.
- Melee comebacks.

## Out of scope

- Loot
- Building
