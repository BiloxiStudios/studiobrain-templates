---
template_version: '1.0'
template_category: entity
id: horror_story_chapters
entity_type: game_mode
created_date: '2026-12-10'
last_updated: '2026-12-10'
status: active
tags:
- example
- uefn-game-design
- puzzle_and_horror
production_status:
  general: concept
  game_uefn: none
  tv_showrunner: none
  notes: Example game mode from the uefn-game-design pack. Rename and adapt before use.
primary_image: ''
name: Horror Story Chapters
family: puzzle_and_horror
mode: horror_story_chapters
tagline: Each chapter, the story gets darker.
inspired_by:
- Horror Stories (Roblox)
- The Mimic (Roblox)
- Horror story islands (UEFN)
platforms:
- uefn
- roblox
is_primary: false
players_min: 1
players_max: 4
team_structure: co_op
team_count: null
join_in_progress: false
session_minutes: 25
round_count: null
round_minutes: null
respawn: instant
end_of_round: Chapter complete.
core_loop:
- action: Play a chapter
  reward: Story
- action: Solve puzzles under threat
  reward: Progress
- action: Unlock the next chapter
  reward: More story
objective: Finish the story.
win_condition: Final chapter.
lose_condition: Checkpoint restart.
fail_states:
- Caught
mechanics:
- Scripted scares
- Chapters
building: 'off'
combat: none
movement:
- walk
- run
- crouch
camera: first_person
in_session_progression: Chapter.
persistent_progression: Chapters.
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
- Trigger
- Audio Player
- NPC Spawner
- Player Checkpoint
verse_systems:
- Chapter state
scene_graph: false
map_scale: medium
memory_notes: Lighting.
audience: Teens who like scares
difficulty: moderate
session_goal: medium
retention_hooks:
- Chapters
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

A chaptered horror story with puzzles and set-piece scares.

## The loop, minute by minute

- **0:00-25:00**: A chapter.

## What makes it fun

- Story and scares.

## Out of scope

- PvP
