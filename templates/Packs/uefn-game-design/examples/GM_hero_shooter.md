---
template_version: '1.0'
template_category: entity
id: hero_shooter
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
name: Hero Shooter
family: competitive_shooter
mode: hero_shooter
tagline: Pick a hero. Build a team. Take the point.
inspired_by:
- Hero shooters (UEFN)
- Arsenal style class shooters (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 6
players_max: 12
team_structure: two_teams
team_count: 2
join_in_progress: true
session_minutes: 12
round_count: 3
round_minutes: 4
respawn: timed
end_of_round: Best of three rounds on objective maps.
core_loop:
- action: Choose a hero with a role
  reward: Abilities and a weapon
- action: Use abilities with the team to win fights
  reward: Ultimate charge
- action: Win the objective
  reward: The round
objective: Win two of three rounds.
win_condition: Two rounds won.
lose_condition: The other team wins two rounds.
fail_states:
- Bad team composition
- Wasted ultimates
mechanics:
- Heroes with cooldown abilities
- Ultimate charge
- Roles
building: 'off'
combat: abilities
movement:
- sprint
- slide
- mantle
- jump
camera: third_person
in_session_progression: Ultimate charge.
persistent_progression: Hero levels.
currencies:
- XP
unlocks:
- New heroes
- Hero skins
leaderboard: persistent
earn_sources:
- Damage
- Healing
- Objective time
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Class Designer
- Class Selector
- Capture Area
- Team Settings & Inventory
- Input Trigger
- HUD Message
verse_systems:
- Ability cooldowns
- Ultimate charge
- Hero roster UI
scene_graph: false
map_scale: small
memory_notes: Ability effects add VFX cost; budget per hero.
audience: Teens and adults who play PvP shooters
difficulty: hard
session_goal: medium
retention_hooks:
- Hero mastery
- Unlocking heroes
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Each player picks a hero with distinct abilities. Team composition and timing decide fights more than aim alone.

## The loop, minute by minute

- **0:00-0:30**: Hero select.
- **0:30-4:00**: Objective fight with abilities.

## What makes it fun

- Many ways to play.
- Big team moments with ultimates.

## Out of scope

- Pay-to-win heroes
