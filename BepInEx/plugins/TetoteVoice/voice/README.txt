Tetote Voice Swap - 自定义角色语音
================================================

功能
----
把每个伙伴/舞伴的每一句语音，替换成你自己的音频文件。
支持游戏原有的音量设置、停止逻辑、口型同步时序，因为它没有绕过游戏的
CRIWARE 播放器，只是把播放的波形源换成了你的音频。

安装
----
把 TetoteVrmPlugin.dll 放进 BepInEx\plugins（和 VRM mod 是同一个 DLL，
不需要额外文件）。第一次启动游戏会自动生成：

    BepInEx\plugins\TetoteVoice\voice\

把你的音频放进去即可；WAV 在游戏启动时立即可用，mp3/ogg 会在启动后
几秒内解码完成（解码完才能被替换）。

日志在哪里（重要）
------------------
不用去翻 BepInEx 的日志。插件会把自己的日志直接写进：

    BepInEx\plugins\TetoteVoice\voice\voiceswap.log

每次启动会重写这个文件。里面会记录：
  - 插件版本、启动时间、语音目录
  - Harmony patch 是否成功（"patched CriAtomExPlayer.SetCue (name id)"）
  - 每个 mp3/ogg 的解码结果
  - 配置 logCues=true 时，每一句被游戏触发的语音：
        19:23:41 [VoiceSwap] SetCue name: V01_0123
  - 每一次实际发生的替换，格式：
        19:23:41 [VoiceSwap] cue=V01_0123 -> V01_0123.mp3 (2ch 44100Hz 176400 bytes)

只要日志里出现 "SetCue name: ..."，就说明拦截生效了；再放上对应文件后
会出现 "cue=... -> ..."。如果这两行都有但没声音，问题在解码/播放层。
如果日志里出现 "Harmony patch failed"，说明 hook 没装上，请把整段报错发来。

角色与语音库的对应
------------------
从游戏 charactertable + texttable 解出的完整对应（详见 voice\banks.txt）：

    bank    角色 ID   角色名            声优
    V01     CHR_01    Dorothy           Inori Minase
    V02     CHR_02    Miyako            Minami Tsuda
    V03     CHR_03    Goare             Tomokazu Sugita
    V04     CHR_04    Fier              Miyuki Sawashiro
    V05     CHR_05    Yuhata            Nobunaga Shimazaki
    V06     CHR_06    Rim               Ari Ozawa
    V07     CHR_07    Nisem             Rina Hidaka
    V08     CHR_08    Pattie            Satomi Sato
    V10     CHR_10    Fran              Rina Kawaguchi
    VC01    CHR_C_01  Hatsune Miku      Crypton Future Media
    VC02    CHR_C_02  Momosuzu Nene     Voice Actor (Themselves)
    V_SYS   -         系统提示音        （日志里的 V00_xxx 都归这里）

每个角色文件夹（Dorothy、Miyako ... System）的 README.txt 也标了
对应角色名、声优和模型。

cue_list.txt 里列出了全部 cue 名，格式是：

    V01 V01_0000 0
    V01 V01_0001 1
    ...

游戏里有"备注"吗？
------------------
没有台词文本。游戏的 texttable 只有 UI 文案，不含每句语音的台词；
角色语音（V01~V10）只有 V01_0000 这样的编号，没有文字说明。

但游戏数据里有一份语义化的 cue 名表，已导出为：

    voice\cue_notes.txt

其中系统/流程语音带明确含义，例如：
    V00_ING_READY      准备
    V00_ING_GO         开始
    V00_SYS_STARTUP01  启动
    V00_SYS_TIMEUP30   剩余 30 秒
角色语音要查具体含义，只能开 logCues=true 实际游玩，从 voiceswap.log
里看哪个编号在哪个场景被触发。

推荐的文件夹结构（已自动生成，直接把音频放进去即可）
------------------------------------------------------
voice\
  System\          系统提示音（日志里的 V00_xxx 都归这里）
  Hatsune Miku\    初音未来
  Momosuzu Nene\   桃铃音音（日志里 VC02_0159 就放这里）
  Dorothy\ Miyako\ Goare\ Fier\ Yuhata\ Rim\ Nisem\ Pattie\ Fran\
                   九个常规角色的语音

文件夹名就是角色名，每个文件夹里都有一份 cue_list.txt 列出全部 cue 名。
文件名用"完整 cue 名"或"裸编号"都行：

  voice\Momosuzu Nene\VC02_0159.mp3   或   ...\0159.mp3
  voice\System\V00_SYS_GPPURCHASE01_EN.mp3
  voice\Dorothy\V01_0000.mp3          或   ...\0000.mp3

也仍然接受 bank 名或角色 ID 做文件夹（等价写法）：
  voice\VC02\0159.mp3      voice\V01\0000.mp3      voice\CHR_01\0000.mp3

注意：V00_xxx 属于 System 文件夹，不是单独建 V00 文件夹。
扩展名支持 .wav / .mp3 / .ogg，匹配时忽略大小写。

推荐先打开未替换 cue 的记录，找出真正触发的 cue，再有针对性地放文件：
    BepInEx\config\sbls.tetote.voiceswap.cfg
    logCues = true
然后正常玩几分钟，voiceswap.log 里会出现 "cue (no replacement): V01_0123"，
把对应文件命名为 V01_0123.mp3 即可。

音频格式
--------
- .mp3 / .ogg：任意常见采样率，单声道或双声道。游戏启动时通过 Unity 的
  解码器转成 16-bit PCM（日志里会打印 "decoded ..."）。
- .wav：必须是 16-bit PCM，单声道或双声道，8k~192kHz。
  24/32-bit WAV、浮点 WAV、ADPCM 都不行。
- .flac / .m4a / .aac 暂不支持。

不符合的文件会在 voiceswap.log 里打印 skip / decode failed，不会影响游戏。

听不到声音 / 只有杂音
--------------------
如果日志里已经有 "decoded ..." 和 "cue=... -> ..."，但游戏里只有杂音，
说明 CRIWARE 的 raw PCM 通道格式不匹配。把配置改成：

    BepInEx\config\sbls.tetote.voiceswap.cfg
    playback = unity

插件会改用 Unity AudioSource 直接播放你的音频，绕过 CRIWARE。
缺点是不再跟随游戏内部的语音音量分类和"停止"调用；好处是一定能出声。
改回 `playback = cri` 就恢复走游戏播放器。

已知限制
--------
- 只替换 PLAY 时使用的波形；游戏内的语音时长/字幕仍按原 cue 的长度计算。
- 如果自定义音频比原语音长，下一段语音可能提前打断它。
- 自定义音频会被整段播放，不继承原 cue 的随机/组合/三选一逻辑。
- 文件名匹配忽略大小写。
- mp3/ogg 解码发生在启动后几秒内；极早触发的语音可能仍是原声。

排错
----
voiceswap.log 里出现 "patched CriAtomExPlayer.SetCue" 表示插件已加载。
第一次播放替换语音时还会出现 "raw PCM voice pool allocated"。
如果听不到声音：
  1. 确认日志里有 "cue=... -> ..."（没有就是文件命名不对）；
  2. 确认 mp3/ogg 有 "decoded ..."（没有就是解码失败）；
  3. 确认 WAV 是 16-bit PCM。
