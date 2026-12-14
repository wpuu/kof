# KOF98-CONCERT-HALL-ART-BGM-001｜BGM 初步基线对照与美术归档读回

## 实际归档证据
- 美术归档提交：ea4bd26668f69d19888602b5be40118ac713cee1
- design/kof98-concert-hall-selected-art.zip：738271 bytes，SHA-256 ac209b20d03c9f5f684f39448899a3b40c4c032eba7744f34f9e4de8fd9ca030，Git blob SHA-1 511790b9b87d8a51356e79c7833178e2291634f9。
- 已从 GitHub 按该分支读取完整 base64，长度与源文件匹配，与中转文件的完整 base64 逐字节等价；归档读回通过。
- 完整生成 PNG + 768×256 PNG 大包上传传输失败；当前已验证的 GitHub ZIP 内保存实际用户选定 WebP 和 768×256 PNG，不能说完整生成原图也已上库。

## 新发现：修改版声音成员不能当成原版
检索到 2026-12-14 的历史只读报告 KOF98_Corner_Crossup_Static_Evidence_20261214.txt，记录的是用户此前上传的 41777593-byte ZIP（SHA-256 23ea6a1cb2daf11e852af5b3605792ddc2f863fdcf3e39873867d9fa8e5c85a2），并非已核证当前本地主包。检索到两份历史 ROM 附件；原始字节 materialize 均失败，未读取任何音频成员字节。以下是报告中记录的 CRC 对照 MAME 原版 ROM 定义（https://raw.githubusercontent.com/mamedev/mame/master/src/mame/snk/neogeo.cpp，ROM_START(kof98)）：

| 成员 | 大小 | 历史修改版报告 CRC32 | MAME 原版 CRC32 |
|---|---:|---|---|
| M1 | 262144 | a416260e | 4ef7016b |
| V1 | 4194304 | 93804bfe | b9ea8051 |
| V2 | 4194304 | 77acfcae | cc11106e |
| V3 | 4194304 | 33b1e408 | 044ea4e1 |
| V4 | 4194304 | 50c82369 | 7985ea30 |

五个音频相关成员的记录 CRC 均不同。不能把原版 KOF98 音乐、声音驱动、地址表或普通 ADPCM 编码直接当作此修改版的实际规范。差异本身不能证明具体修改了哪些曲目。

## 决策
BGM创作必须依实际主包的地图/队伍/人物选曲逻辑、音乐命令与驱动、原曲循环及声道/存储资源而定。原曲未试听、未提取、未动态跟踪；实际主包未取得。BGM 生成和 ROM 注入暂为 HOLD；不把无基线的 WAV 标为 ROM 可用。仅继续音乐会，竞技场和海滨不再推进。主分支未改，ROM 修改为 0。
