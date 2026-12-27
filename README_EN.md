# Tetote Mod

[中文](README.md)

## Features

- Custom song playback
- VRM model swap and placement
- Voice replacement
- 16:9 widescreen stage (toggle with F1 during gameplay)
- F1 panel background switch

## Installation

1. Download the latest mod archive from this repository's Releases and extract it.
2. This mod runs on the BepInEx loader (5.4.23.2, included in the archive; loader releases: https://github.com/BepInEx/BepInEx/releases).
3. Copy the extracted files into the game root folder.

BepInEx license notice: `LICENSES/BepInEx-MIT.txt`.

## Custom models

Put your `.vrm` model into `BepInEx\plugins\TetoteVrmMod\models\`.

Press F1 in-game and select the model in the panel.

## Widescreen patch

Toggle: During gameplay, press F1 and click "舞台宽屏 16:9: ON / OFF" to switch immediately; you can switch back to 9:16 at any time. The 9:16 framing is automatically restored on song select and result screens.

Applies to: Both official and custom songs, without modifying any chart data. Requires a widescreen display resolution.

## Custom songs

Location: `BepInEx\plugins\CustomSong\songs\`

Chart editor: https://github.com/TUdoudoubudou/tetote-chart-editor
