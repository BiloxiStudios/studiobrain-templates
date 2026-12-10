---
template_version: '1.0'
template_category: entity
id: life_roleplay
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
name: Life Roleplay Town
family: roleplay_and_world
mode: life_roleplay
tagline: Pick a house. Pick a job. Live your story.
inspired_by:
- Brookhaven RP and Berry Avenue RP (Roblox)
- Roleplay towns (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 32
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 40
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; free play.
core_loop:
- action: Choose a house and a look
  reward: Identity
- action: Roleplay with others around town
  reward: Stories
- action: Use props, cars and jobs
  reward: More to do
objective: Make up stories with friends.
win_condition: Player-made goals.
lose_condition: No loss.
fail_states:
- None
mechanics:
- Houses
- Vehicles
- Role props
- Outfit changer
building: 'off'
combat: none
movement:
- run
- jump
- drive
camera: third_person
in_session_progression: None; play is open.
persistent_progression: Saved outfits and house.
currencies: []
unlocks:
- Premium houses
- Vehicles
leaderboard: none
earn_sources:
- None
spend_sinks: []
paid_offers: content
uefn_devices:
- Vehicle Spawner
- Item Granter
- Button
- Popup Dialog
- Teleporter
verse_systems:
- House claim
- Outfit save
scene_graph: false
map_scale: large
memory_notes: Many interiors; stream.
audience: Kids and teens who like social play and dress-up
difficulty: casual
session_goal: long
retention_hooks:
- Friends
- Updates
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A town where nothing is required and everything is possible. A top three Roblox game for years.

## The loop, minute by minute

- **0:00-40:00**: Free roleplay.

## What makes it fun

- Freedom.
- Friends.

## Out of scope

- Scoring
