# Super Patch — Jumputi Heroes Custom Character

![Super Patch character artwork](UI_Assets/bt_chara_bigBanner_superPatch.png)

A fan-made Super Patch character package for **Jumputi Heroes**, based on the character from Bobobo-bo Bo-bobo. I created this as a game development project, with a focus on the 2D animation pipeline, runtime asset conversion and integration into the game's character system.

The character was animated in Unity and exported to SpriteStudio binary assets for both SS5 and SS6 players. The package is intended as a resource for community-led Jumputi revival projects and experiments with other compatible runtimes, including my Nintendo 3DS port.

## Animation showcase

Seven animations are included at 30 FPS. The sheets below show sampled frames from Unity (top), the SS6 binary export (middle), and the visual difference (bottom).

| Animation | Play name | Frame comparison |
|---|---|---|
| Idle | `01_wait/01_wait` | [Preview](Previews/01_wait.png) |
| Normal attack | `02_attack/02_attack` | [Preview](Previews/02_attack.png) |
| Damage | `03_damage/03_damage` | [Preview](Previews/03_damage.png) |
| Run | `04_move/04_move` | [Preview](Previews/04_move.png) |
| Victory | `05_win/05_win` | [Preview](Previews/05_win.png) |
| Ultimate attack — Super Hajike Barrage | `06_skill_lv1/06_skill_lv1` | [Preview](Previews/06_skill_lv1.png) |
| Move back | `07_move_back/07_move_back` | [Preview](Previews/07_move_back.png) |

![Super Hajike Barrage animation frame comparison](Previews/06_skill_lv1.png)

## Included files

- `SS5/` — SpriteStudio 5 binary (SSBP format 4), texture atlas and animation metadata.
- `SS6/` — SpriteStudio 6 binary (SSBP format 11), texture atlas and animation metadata.
- `UI_Assets/` — eight character images for banners, thumbnail, panel, cut-in, eye, scene and standard art.
- [Super Patch game design](Super_Patch_GameDesign.txt) — proposed character stats, ability mechanics and level 1–15 progression.
- `Previews/` — comparison sheets for all seven animations.

## Integration and playback

Choose the SS5 or SS6 package that matches your runtime. Keep `SuperPatch.ssbp` with the PNG atlas in the same directory. The `SuperPatch.export.json` file in each folder lists animation names, frame counts, loop arguments and user-data events for gameplay integration.

With a compatible SpriteStudio Cocos2d-x player, load the binary into your resource manager and play the animation names listed above. Return to idle when one-shot animations finish. The skill uses user-data events for hit timing, character capture and release, and the victory animation includes loop markers.

The binaries can also be opened in the custom SSBP preview panel in my Unity SpriteStudio Exporter (`Tools > Animation > SpriteStudio Exporter`). Choose a compatible binary and use the playback controls to inspect its frames; the associated PNG must be available alongside it.

## Credits

Fan character package by [abccrea](https://github.com/abccrea). Super Patch and Bobobo-bo Bo-bobo belong to their respective rights holders. Jumputi Heroes belongs to its respective rights holders. This is an unofficial fan project. No blanket license to third-party intellectual property is granted.
