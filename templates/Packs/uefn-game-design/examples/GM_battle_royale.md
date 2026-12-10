---
template_version: '1.0'
template_category: entity
id: battle_royale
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
name: Battle Royale
family: competitive_shooter
mode: battle_royale
tagline: Drop in, loot up, be the last one standing.
inspired_by:
- Fortnite Battle Royale (UEFN)
- Fortnite Reload (UEFN)
- Island Royale (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 16
players_max: 100
team_structure: squads
team_count: 25
join_in_progress: false
session_minutes: 20
round_count: 1
round_minutes: 20
respawn: none
end_of_round: Victory screen for the last squad, then everyone returns to the lobby.
core_loop:
- action: Choose a landing spot from the bus or drop point
  reward: A starting position with loot nearby
- action: Loot chests and floor spawns
  reward: Weapons, healing and shields
- action: Rotate ahead of the storm while fighting other squads
  reward: Better position and eliminated players' loot
- action: Survive the final circles
  reward: The win
objective: Be the last player or team alive.
win_condition: Your squad is the last one with a living member.
lose_condition: Every member of your squad is eliminated.
fail_states:
- Eliminated by a player
- Caught outside the storm
- Fall damage
mechanics:
- Shrinking storm
- Random loot rarity tiers
- Knock and revive
- Inventory slots
building: 'off'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
camera: third_person
in_session_progression: Loot rarity improves as players find better chests and eliminations drop gear.
persistent_progression: Account level from match XP; win and elimination stats.
currencies:
- XP
unlocks:
- Banner icons
- Victory emotes
leaderboard: persistent
earn_sources:
- Eliminations
- Placement
- Survival time
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Storm Controller
- Player Spawner
- Item Spawner
- Chest
- Elimination Manager
- Round Settings
- Team Settings & Inventory
- Supply Drop Spawner
verse_systems:
- Loot table weighting
- Squad placement tracking for results screen
scene_graph: false
map_scale: large
memory_notes: A large map with many interiors and loot props; keep each zone's props within the memory
  budget and reuse prefabs.
audience: Teens and adults who play PvP shooters
difficulty: moderate
session_goal: quick
retention_hooks:
- One more match after a close loss
- Daily first-win bonus
- Season level track
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

The classic last-team-standing shooter. Up to a hundred players land on one island, scavenge, and fight inside a circle that keeps shrinking until one squad is left.

## The loop, minute by minute

- **0:00-1:00**: Players drop and race for chests near their landing spot.
- **1:00-8:00**: Early fights over loot; the first storm circle forces a rotation.
- **8:00-16:00**: Mid game rotations, third parties and supply drops.
- **16:00-20:00**: Final circles with a handful of squads and a winner.

## What makes it fun

- Every match tells a different story because of landing, loot and circle luck.
- The tension rises steadily as the circle shrinks.

## Out of scope

- Persistent loadouts that carry into a match
- Vehicles beyond a few simple ones
