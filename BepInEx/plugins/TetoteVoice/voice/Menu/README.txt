Menu   (bank Character1)
========================================================
说明    : 菜单 / 开场 / 结算旁白（不属于任何一个角色）
cue 数量: 32

这批 cue 名本身就是场景，看名字就知道该换成什么：
  v_menu_idle          主菜单待机
  v_menu_countdown     主菜单倒计时
  v_result_levelup     结算 · 升级
  v_ingame_posecount1  摆姿势倒计时 1

把音频（.wav/.mp3/.ogg）放进这个文件夹，文件名用完整 cue 名，例如：
  v_result_levelup.mp3

cue_list.txt 是本文件夹的全部 cue 名。
启动游戏后看 voiceswap.log 确认替换：cue=... -> 文件名
