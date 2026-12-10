---
template_version: '1.0'
template_category: entity
id: avatar_creator
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- roleplay_and_world
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Avatar Creator
family: roleplay_and_world
mode: avatar_creator
tagline: Try anything on. Save your look.
inspired_by:
- Catalog Avatar Creator (Roblox)
platforms:
- roblox
is_primary: false
players_min: 1
players_max: 50
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 15
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; free play.
core_loop:
- action: Browse items
  reward: Options
- action: Try them on
  reward: A look
- action: Save or buy
  reward: An outfit
objective: Make a look.
win_condition: Saved outfit.
lose_condition: No loss.
fail_states:
- None
mechanics:
- Catalog browser
- Outfit save
building: 'off'
combat: none
movement:
- run
- jump
- drive
camera: third_person
in_session_progression: Outfit.
persistent_progression: Saved outfits.
currencies: []
unlocks:
- Outfits
leaderboard: none
earn_sources:
- None
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- Not available in UEFN; Roblox catalog APIs
verse_systems:
- Not applicable
scene_graph: false
map_scale: arena
memory_notes: Avatar items.
audience: Kids and teens who like social play and dress-up
difficulty: casual
session_goal: quick
retention_hooks:
- Trying looks
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A Roblox-only tool game. UEFN has no player cosmetic catalog API, so this does not port.

## The loop, minute by minute

- **0:00-15:00**: Trying on.

## What makes it fun

- Self-expression.

## Out of scope

- UEFN version
