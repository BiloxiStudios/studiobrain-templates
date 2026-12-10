---
system_prompt: "Generate a game mode for this project: one playable loop. Say who plays, how a session runs, what the player does each step of the loop and what they get, and how a player wins and loses. Fit the platforms the project targets (a UEFN island holds at most 100 players; a Roblox server at most 700). Use the project's own names, characters, locations and items. Use inspired_by only to say what the mode resembles; never copy another game's names, characters, art, music or levels."
global: false
priority: "high"
entity_type: "game_mode"
template_reference: "GAME_MODE_TEMPLATE.md"

rules:
- id: gm_001
  category: entity_validation
  priority: critical
  rule: "A game mode must name its family, platforms, player range, team structure, core loop and win condition."
  validation_type: error
  applies_to: [game_mode]
  required_fields: [name, family, platforms, players_min, players_max, team_structure, core_loop, win_condition]

- id: gm_002
  category: core_loop
  priority: critical
  rule: "The core loop has at least three ordered steps. Each step says what the player does (action) and what they get (reward), and the last step leads back into the first or ends the session."
  validation_type: warning
  applies_to: [game_mode]
  fields: [core_loop]

- id: gm_003
  category: family
  priority: high
  rule: "family is one of the eleven families in taxonomies/game-modes.yaml. mode should be a mode id from that file when one fits; a new slug is allowed for a mode the list does not have."
  validation_type: warning
  applies_to: [game_mode]
  field: family
  allowed_values: [competitive_shooter, build_and_practice, movement, tycoon_and_simulator, collect_and_raid, survival_and_coop, social_and_party, roleplay_and_world, puzzle_and_horror, sports_and_physics, creative_and_brand]

- id: gm_004
  category: platform_limits
  priority: high
  rule: "players_min is at most players_max. When platforms includes uefn, players_max is at most 100. When platforms includes roblox, players_max is at most 700. schemas/game_mode.json enforces the platform caps on example entities."
  validation_type: warning
  applies_to: [game_mode]
  fields: [players_min, players_max, platforms]

- id: gm_005
  category: session_shape
  priority: medium
  rule: "Round fields agree with the session: round_count times round_minutes is close to session_minutes, and an endless or persistent mode leaves round_count empty."
  validation_type: warning
  applies_to: [game_mode]
  fields: [session_minutes, round_count, round_minutes]

- id: gm_006
  category: win_and_lose
  priority: high
  rule: "The win condition is something a player can check during play. A mode with no hard loss (sandbox, roleplay, idle) says so in lose_condition instead of leaving it empty."
  validation_type: warning
  applies_to: [game_mode]
  fields: [win_condition, lose_condition]

- id: gm_007
  category: economy
  priority: medium
  rule: "Every currency has at least one earn source and one spend sink. paid_offers says what money can buy. Random paid rewards must disclose their odds and follow the platform's rules for minors."
  validation_type: warning
  applies_to: [game_mode]
  fields: [currencies, earn_sources, spend_sinks, paid_offers]

- id: gm_008
  category: uefn_build
  priority: medium
  rule: "When platforms includes uefn, list the Creative devices and Verse systems the build needs, and say in memory_notes what drives the island memory budget. Name devices as they appear in the UEFN device list."
  validation_type: info
  applies_to: [game_mode]
  fields: [uefn_devices, verse_systems, memory_notes]

- id: gm_009
  category: originality
  priority: high
  rule: "inspired_by names published games only as reference. The mode's name, characters, art, music and levels are the project's own; do not reuse another game's trademarks or content."
  validation_type: warning
  applies_to: [game_mode]
  fields: [name, inspired_by]

- id: gm_010
  category: links
  priority: medium
  rule: "characters, locations, items, style_bible and gdd hold ids of entities that exist in this project."
  validation_type: info
  applies_to: [game_mode]
  fields: [characters, locations, items, style_bible, gdd]

- id: gm_011
  category: primary_mode
  priority: medium
  rule: "A project marks exactly one game mode is_primary: true. That one feeds the project brief that agents read."
  validation_type: info
  applies_to: [game_mode]
  field: is_primary
---

# Game Mode Rules

Rules for the `game_mode` entity from the `uefn-game-design` pack. A game mode
is one playable loop. The template is
`templates/Packs/uefn-game-design/templates/GAME_MODE_TEMPLATE.md`, the schema
is `schemas/game_mode.json`, and the family and mode vocabulary is
`taxonomies/game-modes.yaml`.

Only `gm_001` is an error: a quick-created game mode with a name, family,
platforms, player range, team structure, loop and win condition is never
refused. The other rules are warnings or notes for generation and review.
