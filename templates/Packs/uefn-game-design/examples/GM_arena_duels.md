---
template_version: '1.0'
template_category: entity
id: arena_duels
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
name: Arena Duels
family: competitive_shooter
mode: arena_duels
tagline: One opponent. First to five rounds.
inspired_by:
- RIVALS (Roblox)
- 1v1 arenas (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 2
players_max: 2
team_structure: free_for_all
team_count: null
join_in_progress: false
session_minutes: 6
round_count: 9
round_minutes: 0.5
respawn: none
end_of_round: First to five round wins takes the match.
core_loop:
- action: Pick a weapon loadout before the round
  reward: Your kit
- action: Duel in a small arena
  reward: The round
- action: Adjust your loadout between rounds
  reward: A counter to the opponent
objective: Win five rounds first.
win_condition: Five rounds won.
lose_condition: Opponent wins five.
fail_states:
- Eliminated in the round
mechanics:
- Loadout pick
- Short rounds
- Ranked matchmaking
building: 'off'
combat: ranged
movement:
- sprint
- slide
- mantle
- jump
camera: third_person
in_session_progression: Round score.
persistent_progression: Rank and weapon levels.
currencies:
- Coins
- XP
unlocks:
- Weapons
- Weapon skins
leaderboard: persistent
earn_sources:
- Wins
- Daily challenges
spend_sinks:
- Weapon unlocks
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Class Selector
- Item Granter
- Round Settings
- Elimination Manager
- Score Manager
verse_systems:
- Duel queue and pairing
- Rank rating
scene_graph: false
map_scale: arena
memory_notes: Tiny arenas; cheap.
audience: Teens and adults who play PvP shooters
difficulty: hard
session_goal: quick
retention_hooks:
- Ranked ladder
- Weapon collection
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Tight one versus one duels in rotating arenas. Short rounds, loadout counters and a ranked ladder.

## The loop, minute by minute

- **0:00-6:00**: Nine or fewer quick rounds.

## What makes it fun

- Pure skill.
- Fast matches.

## Out of scope

- Teams
