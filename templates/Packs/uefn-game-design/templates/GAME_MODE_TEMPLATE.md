---
# METADATA (REQUIRED)
# NOTE: Section headers (like "# METADATA") are for documentation only - DO NOT include them as literal content
template_version: "1.0"
template_category: "entity"
ui_icon: "Gamepad2"
ui_color: "#8B5CF6"
editable: true
marketplace_eligible: true
id: "unique_lowercase_id"  # Must match folder name (e.g., island_royale)
entity_type: "game_mode"
folder_name: "GameModes"
file_prefix: "GM_"
asset_subfolders:
  - images
  - diagrams
  - references
created_date: "YYYY-MM-DD"
last_updated: "YYYY-MM-DD"
status: "draft"  # active, draft, archived, deprecated, prototype
associated_rules: ["GAME_MODE_RULES"]
associated_skills: []
tags: []

# FIELD WIDGET CONFIGURATION
field_config:
  family:
    widget: select
    options: ["competitive_shooter", "build_and_practice", "movement", "tycoon_and_simulator", "collect_and_raid", "survival_and_coop", "social_and_party", "roleplay_and_world", "puzzle_and_horror", "sports_and_physics", "creative_and_brand"]
  platforms:
    widget: multi-select
    options: ["uefn", "roblox", "other"]
  team_structure:
    widget: select
    options: ["solo", "duos", "squads", "two_teams", "many_teams", "free_for_all", "co_op", "one_versus_many"]
  respawn:
    widget: select
    options: ["none", "timed", "instant", "limited_lives"]
  building:
    widget: select
    options: ["off", "on", "limited"]
  combat:
    widget: select
    options: ["none", "ranged", "melee", "abilities", "mixed"]
  camera:
    widget: select
    options: ["third_person", "first_person", "top_down", "side", "fixed"]
  leaderboard:
    widget: select
    options: ["none", "session", "persistent"]
  paid_offers:
    widget: select
    options: ["none", "cosmetic", "convenience", "content"]
  map_scale:
    widget: select
    options: ["arena", "small", "medium", "large", "open_world"]
  difficulty:
    widget: select
    options: ["casual", "moderate", "hard", "expert"]
  session_goal:
    widget: select
    options: ["quick", "medium", "long"]
  core_loop:
    widget: object-array
  characters:
    widget: entity-multiselect
  locations:
    widget: entity-multiselect
  items:
    widget: entity-multiselect

# PRODUCTION STATUS TRACKING
production_status:
  general: "concept"        # concept, in_progress, needs_work, narrative_done, art_done, complete
  game_uefn: "none"         # none, planned, in_progress, review, published, live
  tv_showrunner: "none"     # none, planned, in_progress, review, episode, current, archived
  notes: ""

# PRIMARY IMAGE
primary_image: ""           # Path to primary image (set via EntityAssets component)

# IDENTITY (REQUIRED)
name: "Game Mode Display Name"
family: "competitive_shooter"   # A family id from taxonomies/game-modes.yaml
mode: "battle_royale"           # A mode id from taxonomies/game-modes.yaml, or your own slug
tagline: ""                     # One line a player reads on the island card
inspired_by: []                 # Free text: games or islands this resembles, with platform
platforms: ["uefn"]             # uefn, roblox, other
is_primary: true                # The one game mode a project brief reads first

# PLAYERS (REQUIRED)
players_min: 1
players_max: 16                 # UEFN max 100, Roblox max 700
team_structure: "free_for_all"  # solo, duos, squads, two_teams, many_teams, free_for_all, co_op, one_versus_many
team_count: null
join_in_progress: true

# SESSION
session_minutes: 10
round_count: null               # null for endless or persistent play
round_minutes: null
respawn: "instant"              # none, timed, instant, limited_lives
end_of_round: ""

# CORE LOOP (REQUIRED: at least three steps)
core_loop:
  - action: "What the player does first"
    reward: "What they get"
  - action: "What they do with it"
    reward: "What that gets them"
  - action: "How it closes the loop"
    reward: "Why they start again"
objective: ""
win_condition: ""               # Required
lose_condition: ""
fail_states: []

# MECHANICS
mechanics: []
building: "off"                 # off, on, limited
combat: "none"                  # none, ranged, melee, abilities, mixed
movement: []
camera: "third_person"          # third_person, first_person, top_down, side, fixed

# PROGRESSION
in_session_progression: ""
persistent_progression: ""
currencies: []
unlocks: []
leaderboard: "none"             # none, session, persistent

# ECONOMY
earn_sources: []
spend_sinks: []
paid_offers: "none"             # none, cosmetic, convenience, content

# BUILD NEEDS (UEFN)
uefn_devices: []                # Creative devices, e.g. "Elimination Manager"
verse_systems: []               # Verse beyond devices, e.g. "persisted inventory"
scene_graph: false
map_scale: "small"              # arena, small, medium, large, open_world
memory_notes: ""

# AUDIENCE
audience: ""
difficulty: "casual"            # casual, moderate, hard, expert
session_goal: "quick"           # quick, medium, long
retention_hooks: []

# LINKS (ids of other entities in this project)
characters: []
locations: []
items: []
style_bible: null
gdd: null
---

## Pitch

[Two or three sentences a player would understand: what you do and why it is fun.]

## The loop, minute by minute

- **0:00-1:00**: [What happens first.]
- **1:00-...**: [The middle of a session.]
- **...-end**: [How a session ends.]

## What makes it fun

- [The feeling this mode is built around.]

## Out of scope

- [What this mode deliberately does not do.]
