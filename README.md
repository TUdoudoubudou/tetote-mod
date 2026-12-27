# Tetote 模组

[English](README_EN.md)

## 功能

- 自制谱播放
- VRM 模型换装与摆位
- 语音替换
- 16:9 宽屏舞台（游玩中按 F1 切换）
- F1 面板背景切换

## 安装

1. 从本仓库 Releases 下载最新版模组压缩包并解压。
2. 模组基于 BepInEx 5.4.23.2 加载器运行（包内已包含；加载器发布页：https://github.com/BepInEx/BepInEx/releases）。
3. 把解压后的文件复制到游戏根目录即可。

BepInEx 许可声明见 `LICENSES/BepInEx-MIT.txt`。

## 自定义模型使用

vrm 模型放进 `BepInEx\plugins\TetoteVrmMod\models\`。

进游戏按 F1，在面板中选择要使用的模型。

## 宽屏补丁使用

开关：游玩画面中按 F1，点「舞台宽屏 16:9: ON / OFF」立刻生效，可随时切回 9:16；选曲、结算等界面会自动恢复竖屏。

适用：官方曲与自制曲都生效，不改任何谱面数据；需要屏幕本身为宽屏分辨率。

## 自制歌曲

存放位置：`BepInEx\plugins\CustomSong\songs\`

编辑器项目：https://github.com/TUdoudoubudou/tetote-chart-editor
