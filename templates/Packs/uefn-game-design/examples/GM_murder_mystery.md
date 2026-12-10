---
template_version: '1.0'
template_category: entity
id: murder_mystery
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- social_and_party
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Murder Mystery
family: social_and_party
mode: murder_mystery
tagline: One murderer. One sheriff. Everyone else, survive.
inspired_by:
- Murder Mystery 2 (Roblox)
- Murder Mystery (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 16
team_structure: one_versus_many
team_count: 3
join_in_progress: false
session_minutes: 12
round_count: 4
round_minutes: 3
respawn: none
end_of_round: Roles reassigned each round.
core_loop:
- action: Receive a secret role
  reward: A goal
- action: Innocents gather coins and watch
  reward: Clues
- action: Sheriff finds the murderer; murderer eliminates everyone
  reward: The round
objective: Achieve your role's goal.
win_condition: Murderer eliminates everyone, or the sheriff stops them.
lose_condition: The other side wins.
fail_states:
- Sheriff shoots an innocent
mechanics:
- Hidden roles
- One knife
- One gun
building: 'off'
combat: mixed
movement:
- run
- jump
camera: third_person
in_session_progression: Coins.
persistent_progression: Knife and gun skins, trading.
currencies:
- Coins
unlocks:
- Knife skins
- Gun skins
leaderboard: session
earn_sources:
- Coins on map
- Wins
spend_sinks:
- Cosmetic unlocks
paid_offers: cosmetic
uefn_devices:
- Class Designer
- Team Settings & Inventory
- Item Granter
- Collectible Object
- Round Settings
verse_systems:
- Secret role assignment
- Gun drop
scene_graph: false
map_scale: small
memory_notes: Cheap.
audience: All ages; friend groups and parties
difficulty: casual
session_goal: quick
retention_hooks:
- Skin trading
- Roles
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

One of the most played games on Roblox for years. Hidden roles in a small map.

## The loop, minute by minute

- **0:00-12:00**: Four rounds.

## What makes it fun

- Suspicion.
- Clutch sheriff shots.

## Out of scope

- Gore
