# KOF98-CONCERT-HALL-BGM-009｜Neo Geo原生音乐移植案例与Kawaks边界
日期：2026-12-15。继承BGM-008。仅研究，不施工、不要求上传ROM、不使用Codex、不修改主包/主分支/模拟器。音乐会 Resonant Objects、三神器 Fictitious or Real 均为已选定的KOF XV原曲；背景均已选定，不重做，竞技场/海滨排除。Neon Encore留作历史候选，不替代原曲。

## 结论与证据等级
原生V ROM录音音乐移植路线已有现实案例，不再只有理论芯片规格；仍没有证据证明用户所用Kawaks构建、当前修改版M1及安全V区容量可直接支持两首曲目。区分作者发布/自报、第三方实机演示、模拟器源码收录、独立实际执行；本轮仅做公开资料与源码核对，未下载ROM、补丁、原曲，未运行任何案例、未试听视频音轨，不作音质主观评价或实测承诺。

## A. 最有可迁移价值的版本：pierpa86的ZinTricK（2026-07-05）
作者发布 https://www.arcade-projects.com/threads/gin-trick-mvs-complete-cd-audio-porting-release.37782/ ，论坛目录 https://www.arcade-projects.com/forums/neo-geo-mvs-and-aes.31/page-3 确认日期。作者称保留CD原声音驱动并针对MVS的音效页面/槽位调整，原音效放V1，音乐放音效之后的V2–V4；作者报告实体硬件测试。M1 128KiB，V1–V4各4MiB（总16MiB）；并提醒实体卡需要合适的板/适配器或银行切换技术。
交叉核对HBMAME neogeohb.cpp 的 ROM_START(zintrick07) 注释zintrckbp：
https://github.com/Robbbert/hbmame/blob/master/docs/release/src/hbmame/drivers/neogeohb.cpp
| 成员 | 作者公布CRC32 | HBMAME CRC32 |
|---|---|---|
| P1 | 23074a8d | 23074a8d |
| M1 | 6d5b66cf | 6d5b66cf |
| V1 | ca4c57e1 | ca4c57e1 |
| V2 | c4c82a19 | c4c82a19 |
| V3 | b3fad4c1 | b3fad4c1 |
| V4 | 4e77adac | 4e77adac |
各项SHA-1亦一致，确认相同文件定义（未取得实际文件）。HBMAME发布日志2026-08-03/0.289.1收录zintrick07：https://github.com/Robbbert/hbmame/blob/master/docs/release/docs/hbnew.txt 。不能由region名称adpcma推出编码类型；该版本采样率、B寄存器轨迹、可独立验证的Kawaks兼容性均未知。该例的V1音效与V2–V4音乐布局仅可参考，绝不能照抄覆盖KOF98的V2–V4。

## B. Crossed Swords II Full CD Audio（pierpa86，2026-05-12发布，后续更新至08-20）
作者说明 https://www.arcade-projects.com/threads/crossed-sword-ii-mvs-full-cd-audio-stage2-release.37356/ ：把CD曲目放在音效后可用空间，BGM采用同一单声道录音送左右输出以节约容量；后续版本改为基于原CD声音驱动，保留立体声音效和FM，不使用全替换NGFX驱动。独立第三方AES运行视频2026-07-24：https://www.youtube.com/watch?v=a5eA8XtV4_Q 。社区对发布版保留音效的讨论 https://www.reddit.com/r/neogeo/comments/1v0tvy7/crossed_swords_ii_complete_cartridge_version_with/ 。此为第三方视频自述实际播放证据，未亲自播放或测量音质。HBMAME 2026-06-19 0.288.2收录 csw2 full CD music；ROM_START(csw2) / csw2s01 均为M1 128KiB、4×4MiB V ROM（同上源码）。6月HBMAME版本与7月演示/8月更新的完整二进制版本关系未核证，不能混称同一个版本。
WinKawaks站列有旧 crsword2 转换版（V1 2MiB，CRC 22d4b93b；M1 128KiB，CRC 63e28343）：https://www.kawaks.org/roms/neogeo/crsword2.htm 。与HBMAME全CD音乐版的4×4MiB和M1 CRC不同，不能据旧版支持列表断言2026版也支持。采样率、实际编码/播放寄存器及Kawaks兼容未核证。
反证：2024年旧CD音乐版采用全替换NGFX驱动后，玩家报告原立体声音效被折为单声道且部分音乐循环/码率不佳：https://www.arcade-projects.com/threads/crossed-sword-2-with-full-cd-sound-track.31866/ 。应保留现行KOF98驱动而非整体替换。

## C. 明确声明ADPCM-B整曲录音的其他发布案例
- PepAlacant于2026-11-18发布独立ZinTrick .neo BPS补丁，明确用ADPCM-B播放CD音乐，基准CRC 5CEA990F：https://pepalacant.itch.io/oshidashi-zintrick-for-neogeo-mvsaes-with-cd-music 。这是另一个发布者的不同版本，不能把其ADPCM-B说明与pierpa86的CRC/实机证据合并为同一版本的事实。采样率、目标V区大小、第三方实测及Kawaks未核证，14MB是补丁文件大小而非运行V区大小。网页直接打开失败，依据索引摘要。
- Bubble Bobble Neo Geo移植（2026-10-28）：作者称整曲ADPCM-B录音，下载.neo标注15 MB（整文件不是V区容量）：https://pepalacant.itch.io/bubble-booble-arcade-conversion-to-megadrive 。实际用户在BackBit MVS反馈首关音乐中断，后称更新修复，参见同作者Street Smart页面 https://pepalacant.itch.io/street-smart-neogeo-conversion 。仍有其他音乐短曲故障反馈，不能保证所有功能完好，采样率/Kawaks未知。
- Tiger Road（2026-10-27）：初版作者明确报告33kHz ADPCM-B整段音乐与原生FM模式选择；后续因循环与M1空间限制移除ADPCM-B录音，改为两种原生合成版本：https://pepalacant.itch.io/tiger-road-arcade-neogeo-conversion 。此为实际可实现路线及失败边界，不能将当前最新版当作成功保留33kHz录音的证据。
- 2019年NGFX用户报告：BGM 44.1kHz ADPCM-B，短音效18.5kHz ADPCM-A，M1 64KiB、Vx设置1MB；另一位开发者次日确认BGM可用：https://www.yaronet.com/topics/190916-sound-with-neo-geo-dev-kit-and-ngfx 。自报运行成功，不证明长曲、音质、硬件或Kawaks独立验收；1MB理论仅约47.55秒44.1kHz单声道数据，亦不能证明分钟级长度。
- NGFX作者2021年说明单B声道适用于长循环音乐、A1-5普通音效、A6高优先级长音效；同时存在长音频部分播放问题的用户反馈：https://www.yaronet.com/topics/188955-ngfx-soundbuilder/3 。研究现成驱动设计，不整体移植NGFX。逆向说明：https://retroroundup.com/2023/04/11/ngfx-soundbuilder/ 。
- 已公开原创独立测试程序（含源码）：https://ajworld.net/neogeodev/ 的ADPCM-A/B test及ADPCM-B Playback Demo；后者已标为deprecated。本轮仅定位，未下载、运行或生成测试程序。今后如获用户施工授权，可先用独立测试程序核验目标Kawaks，不依赖主ROM。
- 2011年开发者报告Blazing Star与Strikers 1945 Plus原生BGM使用ADPCM-B：https://www.yaronet.com/topics/137177-moved-new-happy-new-neogeo-cd 。可作为标准游戏参考线索，未核实实际寄存器日志/具体采样率，不能作为确定成功证明。

## D. 同游戏KOF98扩容案例与Kawaks风险
- EGHT 2009 Anniversary Edition的社区发布者报告WinKawaks Plus运行，DAT样本V1–V4各4MiB，V5位于0x1000000且4MiB，合计20MiB；另称部分新增角色无语音。https://kofonteam.blogspot.com/2009_10_10_archive.html 。这是特定Plus/loader，而非标准Kawaks证明，也非44.1kHz ADPCM-B证明。2013年有Kawaks Ultra Plus 1.1专用整合，附自动ROM数据与加载插件：https://amuseworld.tistory.com/839 。
- MiSTer维护者2023年7月为KOF98AE/UM报告的异常音频增加非标准32MB ADPCM-A银行支持，后续仍报告UM音频问题。https://github.com/MiSTer-devel/NeoGeo_MiSTer/issues/188 。明确不能把扩大V ROM加载、样本地址可达、全部音效正确播放视为同一件事。原版24位寻址16MiB；额外银行属于非标准扩展。用户历史主包V区仍是16MiB，不能从上述例子推定可追加V5。
- WinKawaks原版KOF98档案：https://www.winkawaks.org/roms/neogeo/kof98-download.htm ，M1 256KiB，4×4MiB V ROM。官方FAQ https://www.kawaks.org/FAQ.htm 说明CRC审计；1.13更新记录 https://www.kawaks.org/release/release1.13.htm 提到ADPCM输出调整，未证明该版本的ADPCM-B高采样率/共享映射。历史版Kawaks支持Neo Geo不等于特定长曲ROM可正确运行。

## E. 排除伪同类路线
- Steam KOF2002UM arranged music mod https://steamcommunity.com/sharedfiles/filedetails/?id=2163840223 是现代PC版音乐替换，非MVS/AES ROM原生采样。
- NG+（2026-09-28首发）https://arcadepatches.com/ng-plus/ 使用定制MiSTer内核和CD编曲资源/音乐命令映射，非标准Kawaks原生V ROM。保真路线有启发但不符合本项目不换模拟器的当前目标。
- Crossed Swords 2 Reconstructed Cartridge Music（Neo-Alec，2026-10-30）是原生MML+乐器样本重构，不是保留CD录音的版本；作者报告M1/P1/V1改动及缺失乐器替代；https://neo-geo.com/forums/index.php?threads%2Fcrossed-swords-2-reconstructed-cartridge-music.274094%2F= 。对照演示 https://www.youtube.com/watch?v=ubjAZNXA6vU ，不作为两首KOF XV原录音的移植方案。

## F. 裁决与下一步
高保真路线已有原生移植发布案例与实体播放佐证；优先保留现有驱动，按实际可回收/可用空间分配录音数据，保留音效，不整体替换M1；先44.1kHz、32kHz对比，33kHz为已有案例的中间参照而非目标定值。24kHz作为容量备选。两首完整发行曲长551s，44.1/32/24kHz理论约11.59/8.41/6.31MiB。真实游戏循环未知，不再重复假设减半。实际安全空间、声道可用性、Kawaks映射及M1路径仍HOLD。现阶段可以只读核查既有独立测试程序/驱动和公开案例版本关系，或基于合法音源分析实际音乐循环；未授权施工前不执行测试、不生成补丁。不要求用户上传ROM。不在公开仓库保存他人游戏ROM、音乐或补丁。
阶段方向检查：仅本项目两首BGM，背景冻结，未混入其他项目；既有002–008不覆盖。主ROM修改0，候选ROM0，Codex调用0，新图0。本轮保存009研究证据和可追溯来源；实际声音效果仅有外部报告/视频索引，未独立试听或测量。
