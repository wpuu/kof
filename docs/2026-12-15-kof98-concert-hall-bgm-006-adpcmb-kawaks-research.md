# KOF98-CONCERT-HALL-BGM-006｜ADPCM-B / Kawaks 高保真可行性专项
日期：2026-12-15。仅研究；不施工、不用 Codex、不要求上传 ROM、不改主包/主分支。继承 BGM-005；用户最新纠正：三神器 BGM 已有背景图，不再寻找或生成其背景，具体既有图片 ID/地图触发编号仍未核证。音乐会 Resonant Objects 与三神器 Fictitious or Real 均采用已选 KOF XV 原曲；Neon Encore 保留历史备选。竞技场及海滨继续排除。

## 新的关键证据
1. Neo Geo 8MHz YM2610 的 ADPCM-B 支持约55.56kHz最高采样率、4bit、单声道、256字节地址单位及硬件 repeat。ADPCM-A 固定约18.52kHz，单段不得跨1MiB页。B段可达16MiB，非同样的1MiB限制。左右输出路由不是立体声。来源 https://wiki.neogeodev.org/index.php/ADPCM 、https://wiki.neogeodev.org/index.php/ADPCM_codecs 、https://www.ajworld.net/neogeodev/ym2610am2.html
2. MAME 原版 KOF98 ROM_START 定义仅列 16MiB adpcma 区（V1-V4，各4MiB），M1 256KiB。但同文件 init_ym() 明确在无独立 adpcmb 区时将 B 总线映射到 A 区同一份数据；不能因原版 ROM 定义仅有 adpcma 标签就认定 B 不可用。参考 https://raw.githubusercontent.com/mamedev/mame/master/src/mame/snk/neogeo.cpp （本轮核对 init_ym() 1258-1275、ROM_START(kof98) 7361-7383）。
3. FBNeo 的 neo_run.cpp 同样在无独立 B 区时共享 A 数据指针及大小（790-800）。参考 https://raw.githubusercontent.com/finalburnneo/FBNeo/master/src/burn/drv/neogeo/neo_run.cpp 。这是两个独立模拟器实现的源码证据，不能替代 Kawaks 实测。
4. 实体卡 PCM 芯片可以复用 A/B 数据总线；两个24位地址空间不意味着现有4个 V ROM 自动获得32MiB存储空间。标准地址范围为0至0xFFFFFF；无证据支持当前版本新增第5个V文件或扩容。参考 https://wiki.neogeodev.org/index.php/PCM 、https://wiki.neogeodev.org/index.php/YM2610_ADPCM_bus 。
5. WinKawaks 官方1.08更新记录的索引摘要说明模拟器输出采样率默认44100，支持音频缓冲参数；原始发布页本轮直接打开失败。官方FAQ说明 ROM 审计校验。https://www.kawaks.org/release/release1.08.htm 、https://www.kawaks.org/FAQ.htm 。未获取用户正在用的Kawaks构建版本、配置或可审计的B映射实现；不承诺兼容。输出采样率与 ROM 内音源采样率不同，提高输出率不会恢复已丢失频率。

## 证据边界及容量
历史修改版报告仅核证记录的 M1=256KiB、V1-V4总16MiB，音频CRC均与原版不同；无当前主包数据。不能假定任何空闲地址、B声道未用、存在可回收样本或现行驱动格式。实际完整原曲发行时长约294+257秒，不是实测循环长。
按256-byte对齐，完整曲目理论大小（不含引子分段、重新编码填充差异和驱动开销）：
[
  {
    "rate": 44100,
    "bytes": [
      6482944,
      5667072
    ],
    "total": 12150016,
    "totalMiB": 11.587158203125,
    "remainingMiB": 4.412841796875
  },
  {
    "rate": 32000,
    "bytes": [
      4704000,
      4112128
    ],
    "total": 8816128,
    "totalMiB": 8.40771484375,
    "remainingMiB": 7.59228515625
  },
  {
    "rate": 24000,
    "bytes": [
      3528192,
      3084032
    ],
    "total": 6612224,
    "totalMiB": 6.305908203125,
    "remainingMiB": 9.694091796875
  },
  {
    "rate": 18518.5185,
    "bytes": [
      2722304,
      2379776
    ],
    "total": 5102080,
    "totalMiB": 4.86572265625,
    "remainingMiB": 11.13427734375
  }
]
若明确安全可用空间为1/2/4/6 MiB，以下为等分两首后每首可容纳的近似秒数，未扣除额外分段对齐开销；仅容量情景，不是实际空闲空间或音乐裁剪目标：
[
  {
    "availableMiB": 1,
    "secondsPerTrackEqual": [
      23,
      32,
      43,
      56
    ]
  },
  {
    "availableMiB": 2,
    "secondsPerTrackEqual": [
      47,
      65,
      87,
      113
    ]
  },
  {
    "availableMiB": 4,
    "secondsPerTrackEqual": [
      95,
      131,
      174,
      226
    ]
  },
  {
    "availableMiB": 6,
    "secondsPerTrackEqual": [
      142,
      196,
      262,
      339
    ]
  }
]
优先保留自然引子+一轮完整自然循环；发行版重复/淡出需经合法音源分析证实，不能直接剪短。44.1/32/24 kHz 是试听比较档，不以高采样率数值代替音质评价；采样率再高也不可能使4bit ADPCM无损或凭空恢复原始立体声。当前不选定固定采样率、循环长度或分配地址。

## 决策门槛及后续验证方案（未执行）
P0：使用与最终部署相同的 Kawaks 构建、已知安全的独立测试ROM及原创测试信号，确认 B 确实可读现有V区、高采样率和长样本、跨1MiB和4MiB边界、硬件repeat及与A通道混音；不改主包或模拟器、不使用原曲做基础探针。可用MAME/FBNeo作差分参考，不能替代Kawaks。
P1：今后取得实际基线时再检查 M1、P 中音频命令与场景/队伍优先级，B寄存器写入、状态清除、现有B样本/声音抢占、音量/停止/淡出逻辑与所有引用的V区样本。建立分配图，完整保留所有可达音效和现有音乐，未知区禁止覆盖。不得按空白字节或ZIP压缩率判断空闲。B只有一个通道，不能同时播放两首或对同一通道交叉淡化；若原B用于乐器/音效需评估互斥或重配，未经批准不牺牲原功能。
P2：合法无损原曲立体声母带→检查单声道折叠相消→抗混叠重采样→正确ADPCM-B编解码→同音量试听与量化比较44.1/32/24kHz。确认原曲自然循环；引子一次、循环独立样本时考虑256字节边界及解码器状态复位/衔接，硬件repeat仅能重复指定区域，不能自动实现任意引子+循环结构。保持速度、音高、原配器、鼓点及动态。音量在游戏内与语音/招式效果比较，不依靠单独播放器响度判断。
P3：只有安全空间、声道及驱动门槛全部满足才生成隔离候选；保持M1和V原长度优先，其他成员不变，除经证据确认需要最小场景选曲触发修改的P成员。逐项核对加载、音乐触发、切换、无限循环、暂停/恢复、KO/胜利/下一回合、复位、存档/读档（若支持）、密集打击和语音、其他地图回归。若无法在保留原功能条件下接入则停止，不自动覆盖旧歌、不更换模拟器。
## 结论
硬件与现代开源模拟器映射支持：有证据。指定Kawaks构建/当前修改版驱动/安全剩余空间：HOLD，均未实测。现阶段可以继续音乐本身循环研究，不再重复开发通用编码器，不索要ROM。原曲未下载、购买、编码、公开上传；仅保存研究、曲名与来源。本轮主ROM修改0，候选ROM0，Codex调用0。
