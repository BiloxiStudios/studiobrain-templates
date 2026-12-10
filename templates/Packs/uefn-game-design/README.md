# UEFN Game Design: Game Modes

Pack id `uefn-game-design` (SBAI-15488). Data only.

A **game mode** is one playable loop: who plays, how a session runs, what the
player does at each step and what they get, how they win, and what a UEFN
build needs. StudioBrain had no entity for this. UEFN MCP keeps a compatible
copy in each project's brief and reads the same schema, so both products
validate a game mode the same way.

| File | What it is |
|---|---|
| `templates/GAME_MODE_TEMPLATE.md` | The entity template. Folder `GameModes/<id>/`, file prefix `GM_` |
| `layouts/game_mode.layout.json` | Edit form and browse card |
| `examples/GM_*.md` | 113 filled game modes to copy and rename |
| `../../../schemas/game_mode.json` | JSON Schema for the frontmatter |
| `../../../taxonomies/game-modes.yaml` | Family and mode vocabulary (`family`, `mode`) |
| `../../../rules/GAME_MODE_RULES.md` | Generation and review rules (installed through `rulesets`) |

A project may hold several game modes. Mark one `is_primary: true`; that one
feeds the project brief agents read.

## Example game modes

The list was checked on 2026-12-10 against the live UEFN Discover most-played
ranking (livegamepicks.com, peak players on 2026-12-09) and the live Roblox top
games (rovitals.com, 2026-12-10). Each example names what it resembles in
`inspired_by`. That field is a reference only; a project's own mode must use
its own names, characters, art, music and levels.

| Family | Modes | Examples |
|---|---|---|
| Competitive shooter | 14 | [Battle Royale](examples/GM_battle_royale.md), [Respawn Battle Royale](examples/GM_reload_battle_royale.md), [Team Deathmatch](examples/GM_team_deathmatch.md), [Free For All](examples/GM_free_for_all.md), [Gun Game](examples/GM_gun_game.md), [One In The Chamber](examples/GM_one_in_the_chamber.md), [Search And Destroy](examples/GM_search_and_destroy.md), [Capture The Flag](examples/GM_capture_the_flag.md), [Domination](examples/GM_domination.md), [King Of The Hill](examples/GM_king_of_the_hill.md), [Payload Escort](examples/GM_payload_escort.md), [Hero Shooter](examples/GM_hero_shooter.md), [Extraction Shooter](examples/GM_extraction_shooter.md), [Arena Duels](examples/GM_arena_duels.md) |
| Fortnite build and practice | 10 | [Box Fights](examples/GM_box_fights.md), [Zone Wars](examples/GM_zone_wars.md), [1v1 Build Fights](examples/GM_build_fights_1v1.md), [Red Vs Blue](examples/GM_red_vs_blue.md), [The Pit](examples/GM_the_pit.md), [Edit Course](examples/GM_edit_course.md), [Aim Trainer](examples/GM_aim_trainer.md), [Piece Control](examples/GM_piece_control.md), [Warm Up Island](examples/GM_warm_up_island.md), [Scrims](examples/GM_scrims.md) |
| Movement | 12 | [Obby](examples/GM_obby.md), [Difficulty Chart Obby](examples/GM_difficulty_chart.md), [Deathrun](examples/GM_deathrun.md), [Parkour Map](examples/GM_parkour.md), [Vertical Climb](examples/GM_vertical_climb.md), [Dropper](examples/GM_dropper.md), [Speedrun Course](examples/GM_speedrun.md), [Surf And Bhop](examples/GM_surf_and_bhop.md), [Racing](examples/GM_racing.md), [Rocket Racing Track](examples/GM_rocket_racing_track.md), [Kart Racing](examples/GM_kart_racing.md), [Open World Driving](examples/GM_open_world_driving.md) |
| Tycoon and simulator | 13 | [Tycoon](examples/GM_tycoon.md), [Factory Tycoon](examples/GM_factory_tycoon.md), [Clicker Simulator](examples/GM_clicker_simulator.md), [Pet Collecting Simulator](examples/GM_pet_collecting_simulator.md), [Training Simulator](examples/GM_training_simulator.md), [Grow A Garden](examples/GM_grow_garden.md), [Mining Simulator](examples/GM_mining_simulator.md), [Fishing Game](examples/GM_fishing.md), [Restaurant Management](examples/GM_restaurant_management.md), [Incremental Game](examples/GM_incremental.md), [Launch And Climb Simulator](examples/GM_launch_distance.md), [RNG Roller](examples/GM_rng_roller.md), [Job Simulator](examples/GM_job_simulator.md) |
| Collect and raid | 5 | [Collect And Steal](examples/GM_steal_base_raid.md), [Bed Wars](examples/GM_bed_wars.md), [Sky Islands Battle](examples/GM_sky_islands_battle.md), [Lucky Block Battle](examples/GM_lucky_block_battle.md), [Hoard And Protect](examples/GM_hoard_and_protect.md) |
| Survival and co-op | 12 | [Wave Survival](examples/GM_wave_survival.md), [Zombies](examples/GM_zombies.md), [Tower Defence](examples/GM_tower_defence.md), [Unit Collection Tower Defence](examples/GM_unit_gacha_tower_defence.md), [Boss Rush](examples/GM_boss_rush.md), [Dungeon Crawler](examples/GM_dungeon_crawler.md), [Roguelike Run](examples/GM_roguelike_run.md), [Survival Crafting](examples/GM_survival_crafting.md), [Night Survival](examples/GM_night_survival.md), [Raid](examples/GM_raid_boss.md), [Co-op Extraction](examples/GM_extraction_coop.md), [Journey Survival](examples/GM_journey_survival.md) |
| Social and party | 13 | [Party Minigames](examples/GM_party_minigames.md), [Pillars](examples/GM_pillars.md), [Prop Hunt](examples/GM_prop_hunt.md), [Hide And Seek](examples/GM_hide_and_seek.md), [Infection](examples/GM_infection.md), [Tag](examples/GM_tag.md), [Murder Mystery](examples/GM_murder_mystery.md), [Murderers Vs Sheriffs](examples/GM_team_murder.md), [Social Deduction](examples/GM_social_deduction.md), [Floor Is Lava](examples/GM_floor_is_lava.md), [Elimination Rounds](examples/GM_elimination_rounds.md), [Trivia Show](examples/GM_trivia.md), [Chase Escape](examples/GM_chase_escape.md) |
| Roleplay and world | 10 | [Life Roleplay Town](examples/GM_life_roleplay.md), [School And Job Roleplay](examples/GM_school_and_job_roleplay.md), [Pet Raising And Trading](examples/GM_pet_raising_and_trading.md), [Open World RPG](examples/GM_open_world_rpg.md), [Story Adventure](examples/GM_story_adventure.md), [Social Hub](examples/GM_social_hub.md), [Fashion Show](examples/GM_fashion_show.md), [Dance And Rhythm](examples/GM_dance_and_rhythm.md), [Concert Or Event Space](examples/GM_concert_event.md), [Avatar Creator](examples/GM_avatar_creator.md) |
| Puzzle and horror | 9 | [Escape Room](examples/GM_escape_room.md), [Puzzle Chambers](examples/GM_puzzle_chambers.md), [Detective Mystery](examples/GM_detective_mystery.md), [Stealth Heist](examples/GM_stealth.md), [Horror Chase](examples/GM_horror_chase.md), [Horror Story Chapters](examples/GM_horror_story_chapters.md), [Asymmetric Horror](examples/GM_asymmetric_horror.md), [Maze](examples/GM_maze.md), [Hack And Escape](examples/GM_hack_and_escape.md) |
| Sports and physics | 10 | [Vehicle Football](examples/GM_vehicle_football.md), [Football (Soccer)](examples/GM_ball_sports.md), [Volleyball](examples/GM_volleyball.md), [Basketball](examples/GM_basketball.md), [Mini Golf](examples/GM_golf.md), [Fighting Arena](examples/GM_fighting_arena.md), [Battlegrounds Brawler](examples/GM_battlegrounds_brawler.md), [Sumo Knockback](examples/GM_sumo_knockback.md), [Ragdoll Physics Playground](examples/GM_ragdoll_physics.md), [Demolition Derby](examples/GM_demolition_derby.md) |
| Creative and brand | 5 | [Sandbox Building](examples/GM_sandbox_building.md), [Brick Building Island](examples/GM_brick_building_island.md), [Art And Showcase Gallery](examples/GM_art_gallery.md), [Brand Experience](examples/GM_brand_experience.md), [Tutorial Island](examples/GM_tutorial_island.md) |

Device names in `uefn_devices` are starting points from the UEFN device list
as of 43.x; check them against the editor before building.
