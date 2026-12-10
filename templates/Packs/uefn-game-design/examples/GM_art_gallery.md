---
template_version: '1.0'
template_category: entity
id: art_gallery
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- creative_and_brand
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Art And Showcase Gallery
family: creative_and_brand
mode: art_gallery
tagline: Walk the gallery.
inspired_by:
- Gallery and museum islands (UEFN
- Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 32
team_structure: free_for_all
team_count: null
join_in_progress: true
session_minutes: 15
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds.
core_loop:
- action: Walk rooms of exhibits
  reward: Views
- action: Read plaques
  reward: Info
- action: Find the hidden piece
  reward: A badge
objective: See the exhibits.
win_condition: Tour complete.
lose_condition: No loss.
fail_states:
- None
mechanics:
- Exhibits
- Plaques
building: 'off'
combat: none
movement:
- run
- jump
- fly
camera: third_person
in_session_progression: Rooms seen.
persistent_progression: Badges.
currencies: []
unlocks:
- Badges
leaderboard: none
earn_sources:
- Visits
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- Billboard
- Popup Dialog
- Collectible Object
- Audio Player
verse_systems:
- Tour progress
scene_graph: false
map_scale: medium
memory_notes: Art textures; compress.
audience: All ages; builders and visitors
difficulty: casual
session_goal: quick
retention_hooks:
- New exhibits
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A walkable showcase for art or a portfolio.

## The loop, minute by minute

- **0:00-15:00**: Tour.

## What makes it fun

- Discovery.

## Out of scope

- Combat
