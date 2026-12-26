# Super Patch — Jumputi Heroes Custom Character

![Super Patch character artwork](UI_Assets/bt_chara_bigBanner_superPatch.png)

A fan-made Super Patch character package for **Jumputi Heroes**, based on the character from Bobobo-bo Bo-bobo. I created this as a game development project, with a focus on the 2D animation pipeline, runtime asset conversion and integration into the game's character system.

The character was animated in Unity and exported to SpriteStudio binary assets for both SS5 and SS6 players. The package is intended as a resource for community-led Jumputi revival projects and experiments with other compatible runtimes, including my Nintendo 3DS port.

## Animation showcase

Seven animations are included at 30 FPS. These looping GIFs were rendered frame by frame in Unity directly from the SS6 SSBP file using the standalone exporter preview. The comparison sheets show sampled Unity poses (top), binary export poses (middle), and the visual difference (bottom).

| Animation | Animated preview | Play name | Frame comparison |
|---|---|---|---|
| Idle | <img src="Previews/01_wait.gif" width="180" alt="Idle animation"> | `01_wait/01_wait` | [Sheet](Previews/01_wait.png) |
| Normal attack | <img src="Previews/02_attack.gif" width="180" alt="Normal attack animation"> | `02_attack/02_attack` | [Sheet](Previews/02_attack.png) |
| Damage | <img src="Previews/03_damage.gif" width="180" alt="Damage animation"> | `03_damage/03_damage` | [Sheet](Previews/03_damage.png) |
| Run | <img src="Previews/04_move.gif" width="180" alt="Run animation"> | `04_move/04_move` | [Sheet](Previews/04_move.png) |
| Victory | <img src="Previews/05_win.gif" width="180" alt="Victory animation"> | `05_win/05_win` | [Sheet](Previews/05_win.png) |
| Ultimate attack — Super Hajike Barrage | <img src="Previews/06_skill_lv1.gif" width="180" alt="Ultimate attack animation"> | `06_skill_lv1/06_skill_lv1` | [Sheet](Previews/06_skill_lv1.png) |
| Move back | <img src="Previews/07_move_back.gif" width="180" alt="Move back animation"> | `07_move_back/07_move_back` | [Sheet](Previews/07_move_back.png) |

## Included files

- `SS5/` — SpriteStudio 5 binary (SSBP format 4), texture atlas and animation metadata.
- `SS6/` — SpriteStudio 6 binary (SSBP format 11), texture atlas and animation metadata.
- `UI_Assets/` — eight character images for banners, thumbnail, panel, cut-in, eye, scene and standard art.
- [Super Patch game design](Super_Patch_GameDesign.txt) — proposed character stats, ability mechanics and level 1–15 progression.
- `Previews/` — animated GIFs and comparison sheets for all seven animations.

## Integration and playback

Choose the SS5 or SS6 package that matches your runtime. Keep `SuperPatch.ssbp` with the PNG atlas in the same directory. The `SuperPatch.export.json` file in each folder lists animation names, frame counts, loop arguments and user-data events for gameplay integration.

With a compatible SpriteStudio Cocos2d-x player, load the binary into your resource manager and play the animation names listed above. Return to idle when one-shot animations finish. The skill uses user-data events for hit timing, character capture and release, and the victory animation includes loop markers.

## Preview the animations in Unity

Install the standalone [Unity SpriteStudio Exporter](https://github.com/abcCrea/Unity-SpriteStudio-Exporter) using Unity Package Manager's **Install package from git URL** option:

```text
https://github.com/abcCrea/Unity-SpriteStudio-Exporter.git
```

Then open **Tools > Animation > SpriteStudio Exporter** and use its **SSBP Preview** section to load either `SS5/SuperPatch.ssbp` or `SS6/SuperPatch.ssbp` with the matching PNG alongside it. Select an animation and use the playback controls to inspect each frame. The preview uses the binary and texture directly, without requiring the original Unity character project.

## Credits

Fan character package by [abccrea](https://github.com/abccrea). Super Patch and Bobobo-bo Bo-bobo belong to their respective rights holders. Jumputi Heroes belongs to its respective rights holders. This is an unofficial fan project. No blanket license to third-party intellectual property is granted.
