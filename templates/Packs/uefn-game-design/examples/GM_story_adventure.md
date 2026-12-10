---
template_version: '1.0'
template_category: entity
id: story_adventure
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
name: Story Adventure
family: roleplay_and_world
mode: story_adventure
tagline: A story with chapters. Play it with friends.
inspired_by:
- Story islands (UEFN)
- Story games (Roblox)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 4
team_structure: co_op
team_count: null
join_in_progress: true
session_minutes: 30
round_count: null
round_minutes: null
respawn: instant
end_of_round: No rounds; free play.
core_loop:
- action: Follow a chapter's story beats
  reward: Narrative
- action: Solve puzzles and fight
  reward: Progress
- action: Reach the chapter end
  reward: The next chapter
objective: Finish the story.
win_condition: Final chapter complete.
lose_condition: Checkpoint restart.
fail_states:
- Checkpoint restarts
mechanics:
- Chapters
- Dialogue
- Puzzles
building: 'off'
combat: mixed
movement:
- run
- jump
- drive
camera: third_person
in_session_progression: Chapter.
persistent_progression: Chapter progress.
currencies: []
unlocks:
- Chapters
leaderboard: none
earn_sources:
- Chapters
spend_sinks: []
paid_offers: cosmetic
uefn_devices:
- Cinematic Sequence
- Popup Dialog
- NPC Spawner
- Player Checkpoint
- HUD Message
verse_systems:
- Chapter state
- Dialogue
scene_graph: false
map_scale: medium
memory_notes: Cinematics and sets.
audience: Kids and teens who like social play and dress-up
difficulty: moderate
session_goal: medium
retention_hooks:
- New chapters
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A linear story told across chapters.

## The loop, minute by minute

- **0:00-30:00**: A chapter.

## What makes it fun

- Story.

## Out of scope

- PvP
