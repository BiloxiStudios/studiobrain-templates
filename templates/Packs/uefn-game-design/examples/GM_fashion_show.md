---
template_version: '1.0'
template_category: entity
id: fashion_show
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
name: Fashion Show
family: roleplay_and_world
mode: fashion_show
tagline: Dress to the theme. Walk the runway. Get votes.
inspired_by:
- Dress To Impress (Roblox)
- Fashion islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 4
players_max: 16
team_structure: free_for_all
team_count: null
join_in_progress: false
session_minutes: 12
round_count: 3
round_minutes: 4
respawn: instant
end_of_round: Votes reveal a podium each round.
core_loop:
- action: Read the theme
  reward: A brief
- action: Dress up in a timed wardrobe
  reward: A look
- action: Walk the runway and vote
  reward: Stars
objective: Win the vote.
win_condition: Most stars.
lose_condition: Lower votes.
fail_states:
- Off theme
mechanics:
- Wardrobe
- Timed styling
- Voting
building: 'off'
combat: none
movement:
- run
- jump
- drive
camera: third_person
in_session_progression: Stars.
persistent_progression: Unlocked items.
currencies:
- Money
unlocks:
- Clothing items
leaderboard: session
earn_sources:
- Placement
spend_sinks:
- Clothing
paid_offers: cosmetic
uefn_devices:
- Timer
- Popup Dialog
- Teleporter
- HUD Message
verse_systems:
- Wardrobe UI
- Voting
scene_graph: true
map_scale: small
memory_notes: Many outfit parts; that is the game.
audience: Kids and teens who like social play and dress-up
difficulty: casual
session_goal: quick
retention_hooks:
- New themes
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

Timed dress-up to a theme, then a runway and a vote.

## The loop, minute by minute

- **0:00-12:00**: Three rounds.

## What makes it fun

- Creativity.

## Out of scope

- Combat
