# KOF98-005｜IVEX独立Bug Fixes版原始资料及对照审查

日期：2026-12-10。接续b233631。目标是核实IVEX独立Bug Fixes是否明确修复2P背身浮空抢位。只读公开资料/驱动研究，未获得原始游戏P-ROM、未下载ROM、未运行模拟器、不修改ROM。

## 1. 搜索结果与证据限制

以IVEX、KOF98、Bug Fixes、kof98hh29、242hx29、中文/英文背身、版边、2P、修正等组合进行公开搜索；通过GitHub连接器对HBMAME仓库搜索提交关键词kof98hh29、kof98 Bug Fixes、Ivex，均未返回匹配提交（不表示完整历史不存在）。未找到可直接归属于IVEX独立Bug Fixes版的原始说明或独立补丁，也未找到该版2P背身浮空行为实测记录。不能从版本名称推断修复内容。

- 2019-07-10安德烈斯98CP发布说明：https://www.youtube.com/watch?v=mfZBWzfS7OE 。2019-07-09明确修复2P EX闪避攻击死机，不是背身推挤。98CP与IVEX的98C和独立Bug Fixes必须区分。说明中转引IVEX对停止公开更新的声明，但没有独立Bug Fixes修复清单。
- 2018-05-01转载的2018-03-01 Combo更新：https://kof-on.blogspot.com/2018/05/the-king-of-fighters-98-ivex-combo.html 。只泛称修复及新增招式，不证明目标问题。
- 2011-05-20转载的2011-03-14 Combo介绍：https://kofonteam.blogspot.com/2011/05/king-of-fighters-98-ivex-combo-20110314.html 。主要描述CPU连段、AI及部分人物连段系统，不是独立Bug Fixes说明。
- 2008-06-04玩家讨论：https://www.ptt.cc/bbs/KOF/M.1212594466.A.966.html 。有玩家称CPU投技连续抓人问题已修正，未绑定精确版本，无背身浮空推挤证据。
- Combo转载更新说明：https://www.itmop.com/downinfo/244823.html 。包含双方在版边特殊技不可出、防御方向、投技伪连修正；没有明确修复2P浮空抢位。版本与日期须按此前98C资料交叉核对，不能移用于独立Bug Fixes。
- 旧模拟器兼容讨论：https://neo-source.com/index.php?topic=568.15 。2006 Combo驱动有init阶段修改CPU1区域的单字节兼容处理，属不同版本的模拟器兼容线索，不是已确认的背身修复。2018 FBNeo版本记录：https://github.com/finalburnneo/FBNeo/blob/master/whatsnew.html ，确认2018-05-05 Combo的收录，不说明独立版修复内容。

## 2. 实际驱动核对与新对照线索

本轮重新通过GitHub连接器读取Robbbert/hbmame master，src/hbmame/drivers/kof98.cpp，blob a606f0f8bc70e2f969391beb928c6cf0298e37e9：
https://github.com/Robbbert/hbmame/blob/master/src/hbmame/drivers/kof98.cpp

kof98hh29 GAME条目作者ivex、名称Kof'98 (Bug Fixes)、年份1998（不能用该游戏标注年份推断改版发布日期）、使用普通init_neogeo。程序成员：
- 242hx29.p1: 0x100000, CRC32 f881bbc4, SHA1 fc6daf88a16a1132e0b6cc88574217d9a7fdfced
- 242hx29.p2: 0x400000, CRC32 701bb919, SHA1 a68cd50f3558488b3b3a05e0815390c45a04bb29

旧HBMAME 0.198合并集合目录也列这两个CRC：https://www.planetemu.net/rom/hbmame-0-198-roms-merged/kof98-4 。是版本清单交叉证据，不是独立的原始发布证明。

新发现：hh29并非仅有P-ROM变化，其S1/C1/C2与另一集合kof98s14 (Console Mode)共用相同文件和CRC：
- 242h14.s1: 6389fb37
- 242h14.c1: 770043c3
- 242h14.c2: dce7ed5b
在本次读取的驱动所有ROM_START区块中，按这三个CRC检索仅匹配上述两组集合，均三项相同。
Console Mode集合P1 242h14.p1 CRC 61429e3e SHA1 dfdf32ad30ad5fa06174c4e626d054298fe5b333；P2 242h14.p2 CRC 29039af7 SHA1 1eef6baa7b5417c9e39450af1bbf52ee4ad5279f。两组程序不同，图形相同；不能据此断定谁基于谁，也不能断定hh29只改BUG、没有招式或系统变化。可作为辅助对照，减少将共用图形/界面差异误判为核心战斗修正的风险。

## 3. 决策

公开文字证据已连续两轮未能证明目标修复，不再无目标重复搜索。优先取得明确版本且可合法使用的hh29两个P-ROM（CRC/SHA1如上）、2018 kof98cb两个P-ROM（CRC 2565e431/d34a4d38）。如果还需缩小共同改动范围，再加入kof98s14和原版98。只读按程序签名和实际银行布局定位推挤003F0C、同坐标003F46/54/70、坐标比较016B5E、自动翻向016B26、输入分派、浮空推挤开关、版边反推01DDA2和屏幕裁剪090D42的等价控制流，不假定地址相同。若hh29仍存在2P不对称，排除其为成功方案；若不同，需验证是否由真实位置控制而非招式/取消规则变动导致。最后按相同动作条件做1P/2P×左右版边实测，保留合法逆向、穿身、投技。

当前改版八神样本百合折→站C→26D→623D仍缺实际首次异常帧。当前候选0x003F70继续冻结，不能因为找到Bug Fixes版而声称有可移植修复。不改变KOF98-006定稿、004、001及琢磨/哈维D既有成果。当前ROM修改0，候选生成0，未运行Kawaks。