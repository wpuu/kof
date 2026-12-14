# KOF98-CONCERT-HALL-BGM-011｜原版VGM日志取证与现有M1分析工具源码核查

日期：2026-12-15。延续010及用户最新“继续推进”。仅研究，不施工、不使用Codex、不要求上传ROM；不修改主包、主分支、模拟器。音乐会 Resonant Objects、三神器 Fictitious or Real 均为已选定的KOF XV原曲，背景已有；竞技场与海滨排除，Neon Encore留作历史备选。

## 1. 原版实际日志入口（目录证据，不是寄存器证据）
重新读取 MAME 0.289 的 vgmplay/kof98 目录 https://data.spludlow.co.uk/mame/software/vgmplay/kof98 ，共有45项（包含标题、选人、舞台进入音效、战斗音乐、胜利、BOSS、片尾等），芯片标为YM2610。原版曲目与文件校验元数据可见。优先核查以下代表性日志：
| 目录序号 | 名称 | 压缩文件bytes | CRC32 | SHA-1 |
|---|---|---:|---|---|
| 005 | Esaka (Hero Team) | 357737 | bfe8e086 | 9ee852849e55f6b48d18a1220ad3a255be2701c5 |
| 015 | Bloody (Orochi Team) | 510051 | 5c041d82 | fef63b44a779d5cc8aa3c9753177eab8ddcc32db |
| 021 | Stormy Saxophone 2 (Yagami Team) | 377616 | 076a3f07 | 73ee5c6eb4f503e5cbf6e9922464ef2bbd9c0fd4 |
| 025 | The RR (Rugal Bernstein) | 595984 | ecd9b158 | a33e03faba3deb7a001c4941a20f67bf7d76804d |
| 040 | XXX (Boss Stage) | 216363 | 9afeb688 | 0d51b0d309747405caef7c402f4db52484e0b902 |
另有公开音乐目录 https://retro-replay.com/db/neo-geo/the-king-of-fighters-98-the-slugfest/ （列出20条Neo Geo音乐）；前者网页索引可读，但直接打开失败；后者亦仅取得索引，未取得可读VGZ本体。本轮运行环境对vgmrips.net的curl测试返回域名解析失败。未取得实际日志字节，未对以上文件独立计算哈希、解压、解析或试听。目录序号不等于游戏音频命令；压缩文件大小不等于原曲占用V ROM地址。当前原版ADPCM-B启动次数、A/B样本地址及播放用途均未测得，更不能证明修改版B空闲。

## 2. 新发现：针对KOF98的现有只读M1分析技术
公开项目 https://github.com/VagnoSilva/Mega-Drive-Audio-Converter ，核对main HEAD 5cec5e1ff76c4796e620b9292004f67611b21db7，仓库元数据最后推送2026-12-13。README 0.11.2描述KOF94–98抽取与转换。固定源码：
- https://github.com/VagnoSilva/Mega-Drive-Audio-Converter/blob/5cec5e1ff76c4796e620b9292004f67611b21db7/mdconv/neogeo.py
- https://github.com/VagnoSilva/Mega-Drive-Audio-Converter/blob/5cec5e1ff76c4796e620b9292004f67611b21db7/tests/unit/test_neogeo.py
本轮读取完整neogeo.py及测试文件，未安装或运行。实际源码能力：
- 49–76：KOF98明确profile，匹配历史附件的242-m1.bin、242-v1.bin至v4.bin，也支持其他常见命名。类型2作为音乐命令候选。
- 90–123及132–150：识别SNK两类命令分派指令模式；较新驱动按命令减0x20索引类型表，先定位表再枚举音乐。不是当前修改版地址证据。
- 153–242、282–321：模拟Z80固定/银行窗口、2KiB RAM、命令锁存/NMI、YM定时器及音乐使能，记录音频寄存器事件。
- 328–451：通过板状态重复或音符周期估计循环（后者为近似，不能称精确音乐边界）。
- 496–516：按ZIP成员名加载M1和V样本，不含基于用户当前主包的完整身份核证。
- 576–670：读取VGM/VGZ，0x58/59为YM2610端口事件，0x82/83分别A/B样本块，解析等待、循环位置、地址及采样ROM映像。
- 904–943：从ADPCM-A启动位提取六声道样本范围；从ADPCM-B启动位、地址、Delta-N、音量与Repeat位提取样本事件。B速率公式为clock/144 * Delta-N/65536。
- 1260–1293：面向Mega Drive的转换出口。其导出音乐不能替代原始Neo Geo未修改寄存器日志。

## 3. 独立审查发现的限制
该项目是近期公开的音乐转换工具，并非已验证的Kawaks驱动安全审计器。其README关于ADPCM-B带音高乐器转FM的说明提示原版系列存在使用B作乐器的可能性，未给出KOF98逐曲实际事件结果。
1. _in(171–182)未完整实现端口0x06的ADPCM结束状态（未匹配端口返回0）；_out及read_vgm会排除0x1C和部分定时器控制，无法直接核证B退出、A/B状态掩码或旧驱动对结束状态的依赖。
2. find_enable及export_board的发声筛选主要看FM或ADPCM-A启动，可能漏掉纯B或SSG曲目。
3. VGM读取会在缺失A/B映像时使用另一映像作为备选，不能由此推出目标Kawaks或改版的真实总线映射。样本地址可能为日志的映像地址，需验证是否与原版V ROM地址对应。
4. 单元测试包含构造的命令表、人工采样、合成VGM与转换结果验证；不是原版KOF98完整曲目实际捕获报告。未运行测试，不引用通过率。
5. 公开工具源码可用于职责和解析方法参考，许可及复用边界另核；当前不复制/执行、不开发新播放器。

## 4. 后续日志分析的最小证据标准（未执行）
VGM格式：https://vgmrips.net/wiki/VGM_Specification ，参考实现 https://github.com/vgmrips/vgmplay-legacy/blob/master/VGMPlay/VGMPlay.c 。先确认文件哈希与目录身份、VGM头、芯片时钟、循环、命令边界。0x82/83只证明日志带样本数据，不能证明B有实际播放；区分初始化写入、启动、reset、repeat、实际有效音量与声像。应保留原始0x1C/定时器等状态控制事件，不使用转成Mega Drive后的日志。逐曲记录 FM 4个声道、SSG 3个、A1–6、B的启动事件及时间；B样本地址、Delta-N变化、同一短样本不同音高启动为乐器候选，长样本连续/Repeat为录音音乐候选，最终需依据真实事件核证。
样本区间使用实际起止寄存器及256-byte单位转换；按A/B物理映射分别做区间并集，再按证实的共享映射消除重复，不按播放次数累加；压缩VGZ体积及声明映像容量不当作真实占用。静态引用与语音/招式/系统音效覆盖缺失之前，未观测区间不能标记为安全空闲。即使全部原版日志未见B启动，也不能推出修改版B空闲；后者M1/V CRC与原版不同。
候选数据优先005/015/021/025/040，取得其中任一原始日志可先产出第一条真实寄存器统计，随后扩展至原版全部战斗音乐。若公开二进制不可取得，则停止重复检索，保留来源与校验值，不假造计数、地址或占用。另一方向是在合法取得可用M1/V数据时用成熟分析方法只读核对实际驱动，不要求用户在当前阶段上传ROM，不调用Codex。

## 5. 决策及项目完整性
现成工具的源码核查完成；原版VGM二进制0份，实际解析0首，实际B启动统计/占用未知。现阶段仍不能裁定BGM-010架构A（复用原播放）或B（增加局部分支）。原则不变：保留原驱动及原音效，避免直接占B声道或覆盖V区，优先保留原曲完整自然循环与高采样率。现有Kawaks兼容性及两首新曲的实际容量仍HOLD。主ROM修改0，候选ROM0，Codex调用0，新图0；仅归档报告与公开技术来源，无第三方音乐、ROM或源码副本入库。
