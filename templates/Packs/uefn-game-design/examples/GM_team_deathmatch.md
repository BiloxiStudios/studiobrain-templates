---
template_version: '1.0'
template_category: entity
id: team_deathmatch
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
name: Team Deathmatch
family: competitive_shooter
mode: team_deathmatch
tagline: First team to the elimination target wins.
inspired_by:
- Team deathmatch islands (UEFN)
- Arsenal (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 16
team_structure: two_teams
team_count: 2
join_in_progress: true
session_minutes: 10
round_count: 1
round_minutes: 10
respawn: instant
end_of_round: The team with more eliminations at the target or the time limit wins.
core_loop:
- action: Spawn with a chosen class or loadout
  reward: A weapon set
- action: Fight the other team in an arena
  reward: Team score for each elimination
- action: Respawn and rejoin the fight
  reward: Another chance to score
objective: Reach the elimination target first.
win_condition: Your team reaches the target score or leads when time runs out.
lose_condition: The other team reaches the target or leads at time.
fail_states:
- Spawn trapped by the enemy team
mechanics:
- Team score
- Loadout classes
- Spawn protection
building: 'off'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
camera: third_person
in_session_progression: Streak rewards such as better weapons after several eliminations.
persistent_progression: Weapon and class levels.
currencies:
- XP
unlocks:
- Weapon skins
- New classes
leaderboard: persistent
earn_sources:
- Eliminations
- Assists
- Wins
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Team Settings & Inventory
- Class Designer
- Class Selector
- Player Spawner
- Elimination Manager
- Score Manager
- Timer
verse_systems:
- Spawn protection
- Streak rewards
scene_graph: false
map_scale: arena
memory_notes: Small arena; cheap.
audience: Teens and adults who play PvP shooters
difficulty: moderate
session_goal: quick
retention_hooks:
- Weapon progression
- Quick rematches
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Two teams, one arena, a target score. Players respawn instantly so the fight is constant.

## The loop, minute by minute

- **0:00-0:30**: Pick a class and spawn.
- **0:30-9:00**: Continuous fighting; teams trade control of the middle.
- **9:00-10:00**: Final push to reach the target.

## What makes it fun

- No downtime.
- Clear team goal.

## Out of scope

- Objectives beyond eliminations
