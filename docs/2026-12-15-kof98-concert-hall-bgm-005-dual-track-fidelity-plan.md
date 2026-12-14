# KOF98-CONCERT-HALL-BGM-005｜原曲双曲目高保真移植研究

## 用户最新决定
正式选定 KOF XV 两首原版战斗音乐：
1. Resonant Objects (Team Orochi)，OST 第15首，发行版约4:54。固定为音乐会场景目标。
2. Fictitious or Real (Team Sacred Treasures)，OST 第11首，发行版约4:17。纳入目标，暂未指定地图或角色触发规则。
暂停施工，不要求上传 ROM，不使用 Codex；保持主包与主分支不变。保留音乐会美术，竞技场/海滨排除，Neon Encore 002/003 保留历史备选，不替代原曲。

## 已核实的官方来源
- Resonant Objects 官方试听：https://www.youtube.com/watch?v=3VKJu2K1gBQ
- Fictitious or Real 官方队伍视频：https://www.youtube.com/watch?v=OJ1urlbnOW4
- Fictitious or Real 发行音轨：https://www.youtube.com/watch?v=7DFrJcx_sgg
- 发行专辑：https://open.spotify.com/album/3zuWM9zQQzXU6KC8RInj5A
- 44.1kHz/16bit 无损发行（WAV/FLAC/ALAC）：https://ototoy.jp/_/default/p/1293919
- 官方原声发行日期 2022-08-01。原曲源文件须合法取得并确认使用权限；本轮只确认渠道，不下载、不购买、不编码或公开分发原曲。

## 当前 ROM 证据边界
12月14日历史附件报告记录 M1=262144 bytes、V1-V4 各4194304 bytes，V 区共16 MiB；历史修改版 M1/V CRC 均与原版不同。仅有历史证据，未取得现行主包原始字节；实际可用空间、ADPCM-B 映射、占用情况、音乐触发与驱动均未知。16 MiB 为记录的总容量，不能当作空余容量。不能假设音乐按地图而非队伍选曲。不得自动覆写任何既有样本或扩大 V 区。

## 硬件边界
Neo Geo YM2610 8MHz：4 FM、3 SSG、6 ADPCM-A 固定约18518.5Hz、1 ADPCM-B 可变约1.85至55.55kHz；A/B 均4bit编码；地址以256-byte为单位。ADPCM-A单样本不能跨1MiB页，需要分段调度；ADPCM-B单声道输出可路由L/R并有硬件repeat，不是真正双声道。V ROM地址24bit，标准共享V ROM常见上限16MiB，不依赖扩容或特殊模拟器银行映射。来源：https://wiki.neogeodev.org/index.php/ADPCM 、https://wiki.neogeodev.org/index.php/ADPCM_codecs 、https://wiki.neogeodev.org/index.php/YM2610_ADPCM_bus 、https://wiki.neogeodev.org/index.php/PCM 、https://www.ajworld.net/neogeodev/neoguide/?p=3 。
特殊扩容兼容性案例（非本ROM证据）：https://github.com/MiSTer-devel/NeoGeo_MiSTer/issues/188 。

## 容量估算
发行版曲长近似294秒、257秒；不是实际游戏循环时长。4bit单声道编码约bytes=seconds*sample_rate/2；以下按每首向上256-byte对齐的理论值（不含驱动、引子分段及额外开销）。
[
  {
    "rate": 44100,
    "aligned_est_bytes": [
      6482944,
      5667072
    ],
    "total_MiB": "11.59"
  },
  {
    "rate": 32000,
    "aligned_est_bytes": [
      4704000,
      4112128
    ],
    "total_MiB": "8.41"
  },
  {
    "rate": 24000,
    "aligned_est_bytes": [
      3528192,
      3084032
    ],
    "total_MiB": "6.31"
  },
  {
    "rate": 18518.5185,
    "aligned_est_bytes": [
      2722304,
      2379776
    ],
    "total_MiB": "4.87"
  }
]
若实际完整循环两首各120s，44.1kHz约5.05 MiB、32kHz约3.66 MiB、24kHz约2.75 MiB；仅示例，不设为目标曲长。ADPCM-B 44.1kHz双声道无法用单B通道原样播放。保留44.1kHz立体声无损母带用于后续比较。

## 分支决策（仅方案）
1. 优先研究 ADPCM-B 44.1kHz 单声道原曲路线，保留原编曲、速度、鼓点、电吉他与动态；须证明该版驱动/模拟器能访问 B 区、B通道可用、连续安全地址和音效调度无冲突。不能将 4-bit 有损编码称为无损。
2. 如果完整发行版占用过大，优先保留实际游戏的完整音乐引子及一个自然循环（若发行版包含重复或淡出，必须先证实），而非任意剪成48/60/90秒；在同一完整循环上试听比较44.1/32/24 kHz ADPCM-B，依据容量与盲听选择。
3. 如果 ADPCM-B 不可用，研究 ADPCM-A 18.5185kHz 片段链，确认页边界、结束标志、重触发与音效声道；或按原驱动采用合法重新编配的序列曲（不能保证原录音音色）。不默认二者兼容。
4. 保真处理：从合法无损母带出发，检查L/R单声道折叠相消、保持节奏/音高及动态，抗混叠重采样，按实测编码峰值留余量，避免二次有损转码与过度压限；依据游戏曲循环标记或实测波形定义引子和循环，编码后解码比较接缝、失真、响度，最后与游戏内音效混音比较。
5. 未来实施门槛：只读确认主包SHA256、M1命令/选曲优先级、实际V区地址及引用、空闲空间和B通道；在隔离候选中完成曲目切换、长时间连续循环、KO/胜利/下一回合、暂停与复位、角色语音/招式及其他地图音乐回归。以实际Kawaks运行验收。未测试不得声称可用。
6. 如果没有足够空间且用户不批准替换既有曲目，不继续植入；可研究外部模拟器音乐播放作为非ROM保真替代方案，但不作为当前要求的解决结果。

本轮交付：曲目选择、发行来源、容量估算与保真路线研究。无音频下载/编码、无补丁、无ROM写入、无Codex、未要求上传。公开仓库仅保存曲名、来源、研究及有权分发的资产。
