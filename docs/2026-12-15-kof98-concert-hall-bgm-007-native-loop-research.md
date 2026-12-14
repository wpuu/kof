# KOF98-CONCERT-HALL-BGM-007 | 两首KOF XV原曲实际循环研究与容量优化方案

日期：2026-12-15。继承 BGM-006。仅研究，不施工、不要求上传 ROM、不使用 Codex、不修改主包或主分支；三神器已有对应背景图，不找图或生成图。两首原曲已选定，不以 Neon Encore 代替，不恢复竞技场及海滨。

## 1. 实际证据与局限
- Resonant Objects (Team Orochi)，音乐会场景；发行版第15首，约294秒。
- Fictitious or Real (Team Sacred Treasures)，三神器现有场景；第11首，约257秒。
- Spotify 发行曲目表：https://open.spotify.com/album/3zuWM9zQQzXU6KC8RInj5A
- OTOTOY 无损发行渠道（44.1kHz/16bit）：https://ototoy.jp/_/default/p/1293919
- 官方试听： https://www.youtube.com/watch?v=3VKJu2K1gBQ 和 https://www.youtube.com/watch?v=OJ1urlbnOW4
- 社区 KOF XV 音频资源工具：https://gamebanana.com/tools/8707 。说明 KOF XV 使用 Wwise PCK/BNK/WEM。其所述 orange_djs_bgm.pck 不含 XV 本作曲目，优先检查对应版本的 orange_launch.pck 及关联银行，但未实际确认两首曲目的文件 ID。
- 社区 WEM 循环点编辑工具：https://gamebanana.com/tools/9077 。说明可在采样点级写循环定义；其 KOF98_Esaka 示例并非本次两首曲目的循环值，不得挪用。
- vgmstream Wwise 解析源码：https://github.com/vgmstream/vgmstream/blob/master/src/meta/wwise.c 。WEM smpl 块有单个前向循环时读取起点及终点，内部排他终点为原值+1；具体编码与文件仍须核证。
- vgmstream 元数据选项及循环标签：https://github.com/vgmstream/vgmstream/blob/master/doc/USAGE.md 。wwiser 可只读解析 BNK 事件和音乐段落：https://github.com/bnnm/wwiser/blob/master/README.md 与 https://github.com/bnnm/wwiser/blob/master/doc/WWISER.md 。其 TXTP 对动态过渡等特性模拟并不完整。
- 游戏官方 DJ Station 说明：https://www.snk-corp.co.jp/webmanual/kofxv/en/gamemode5.php 。
- 公开 DJ Station 录音视频索引：https://www.youtube.com/watch?v=ze8HYWnkoVI 。Fictitious or Real 章节 08:59 至下一章13:03，间隔244秒；Resonant Objects 21:19 至下一章26:07，间隔288秒。这只是上传者章节间隔，可能含切换或编辑，未试听或分析波形，不能证明原曲独立段长、循环次数或循环点。
- 社区索引表链接：https://docs.google.com/spreadsheets/d/1ShNbP_8RjovOxnbf4YO8u2_kC_Tylhqq1SVl-Lk9ses/edit#gid=1296089359 。本轮公开网页访问、CSV及发布页面访问均失败；未获得表内数据。
- 公开网页检索未找到可核证的两首原始 WEM/BNK 循环采样点。没有下载、解码、录制或分析原曲音频。不能确认发行版是否包含两轮完全一致的循环，不能将发行时长除二当作实际测量结果。

## 2. 后续只读核证路线（方案，未执行）
第一优先：在合法拥有的 KOF XV 音频资源或合法公开的精确循环元数据中，识别实际战斗事件及对应 WEM；读取采样率、总采样、loop flag、起止采样及原文件身份。单独检查 BNK 的事件、music segment、入/出点、轨道及 playlist；DJ Station 与战斗可能采用不同事件。若 WEM 没有循环标签，不等于音乐不循环。WEM 容器循环点、BNK 调度、原版战斗实际播放三者证据须一致或解释差别。
第二优先：若只获得合法原声母带和可用的原版播放参考，对波形重复、节拍及乐句边界、混响尾部及变奏进行验证。用长窗相关/频谱或节拍指纹找候选，随后在波形、音乐结构和三次连续循环试听上复核；仅旋律相似不证明可删掉后续变奏；发行版淡出不能作为战斗循环边界。保存源版本与采样坐标，不伪造时间戳或原曲结构。
若原版为一次引子+自然循环，储存引子一次和完整循环一次；若整体无引子且全段循环，则只储存一轮；若游戏中有动态分段，先按实际顺序评估是否可无损于编曲地重用段落，不能擅自删减独特音乐。ADPCM-B 的硬件 repeat 只能循环指定样本范围，不自动识别引子和循环：引子、循环分段时的驱动衔接、256字节对齐和解码状态重置须实测。若重复样本并非可完整复用，保留其独特段落。优先完整自然循环，其次根据安全容量比较44.1/32/24 kHz。禁止以任意固定秒数截断歌曲或承诺原录音无损。

## 3. 容量模型（仅情景，非实测原曲）
4-bit 单声道 ADPCM-B 理论 bytes=有效储存秒数*采样率/2；本表 MiB 未计段落256-byte向上对齐、驱动及其他数据；551秒为两首发行版时长相加，不是测得循环长度。
采样率顺序：[44100,32000,24000]。
[
  {
    "seconds": 551,
    "reduction_pct": 0,
    "MiB": [
      11.59,
      8.41,
      6.31
    ]
  },
  {
    "seconds": 330,
    "reduction_pct": 40.11,
    "MiB": [
      6.94,
      5.04,
      3.78
    ]
  },
  {
    "seconds": 300,
    "reduction_pct": 45.55,
    "MiB": [
      6.31,
      4.58,
      3.43
    ]
  },
  {
    "seconds": 275.5,
    "reduction_pct": 50,
    "MiB": [
      5.79,
      4.2,
      3.15
    ]
  },
  {
    "seconds": 240,
    "reduction_pct": 56.44,
    "MiB": [
      5.05,
      3.66,
      2.75
    ]
  },
  {
    "seconds": 180,
    "reduction_pct": 67.33,
    "MiB": [
      3.79,
      2.75,
      2.06
    ]
  }
]
若实际证明发行版是两轮完全相同的循环且无独立引子/尾部，275.5秒才是简化模型下的一轮合计，44.1kHz约5.79MiB。一般模型 T=I+nL+F，独特长度 U=I+L=(T-F+(n-1)I)/n，其中 I=引子、L=循环、F=纯发行版结尾额外时间；F 不应混入独特音乐，n 未核证时不能使用模型作实际裁剪依据。
安全可用空间与两首合计理论最大时长（向下取整秒；不计额外对齐开销，需留余量）：
[
  {
    "MiB": 4,
    "total_seconds": [
      190,
      262,
      349
    ]
  },
  {
    "MiB": 5,
    "total_seconds": [
      237,
      327,
      436
    ]
  },
  {
    "MiB": 6,
    "total_seconds": [
      285,
      393,
      524
    ]
  }
]
历史V区共16MiB不等于16MiB可用。实际可用容量、M1调用逻辑、Kawaks ADPCM-B 共享映射及音效冲突仍继承BGM-006的HOLD，不以容量模拟宣告兼容。ZIP压缩不能降低运行时原始采样ROM地址占用。

## 4. 冻结和验收
记录每首曲目 source ID / hash / version / actual event / sample rate / intro samples / loop start / loop end exclusive / loop samples / evidence / segment repeatability / verified decoded and hardware playback 等字段；本轮实际循环点及采样数保留未知。后续只在实际循环证据与安全容量均满足时提出保真移植候选，需比较音量一致的解码音质及循环接缝、节奏、动态、语音/打击音效混音；不得自动修改主包。当前只保存研究和来源链接，不公开分发原曲。ROM修改0，候选ROM0，Codex调用0，新背景图0。
