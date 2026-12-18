# BGM-015｜KOF98舞台与战斗BGM选择关系：以Japan Stage为代表

日期：2026-12-18。承接BGM-014，用户澄清“Stage ID=7只是举例”，目的在于理解任意一个原地图的音乐逻辑后再设计替换。当前上传附件kof98(4).zip已在BGM-014核验，M1/V CRC匹配历史ECK音频组，P1/P2为当前附件指纹。本轮仅研究，不施工、不使用Codex、不修改ROM或主包。

## 1. 先纠正研究对象：舞台不等于战斗BGM
公开KOF98资料将普通舞台选择与曲目/角色主题分开：
- Neo-Geo.com KOF98资料：普通舞台在Team/Single模式自动随机；Versus可选择舞台；只有中Boss和最终Boss有固定关联舞台。https://neo-geo.com/wiki/index.php?title=The_King_of_Fighters_%2798
- 公开曲目命令表 BridgeM1：$51 Japan (Japan Stage Intro)，$53 Korea Stage Intro，$52 Spain Stage Intro，$54 USA Stage Intro；这些是舞台入场音效/短cue，不是持续战斗BGM。https://github.com/Fujix1/BridgeM1/blob/7bd429f7e73c9b3680238074e36b2766973d0b1e/lists/en/kof98.lst
- 同一曲目表的持续战斗曲按队伍或角色命名：$30 Esaka? (Main Character Team)、$31 Kurikinton、$32 Art of Fight、$33 Rumbling on the City、$34 Psycho Soldier、$35 Fairy、$37 Bloody、$38 Stormy Saxophone 2、$3C C62、$3D Blue Mary's Blues、$3E London March、$40 Still Green、$41 The RR、$42 Esaka、$3F Stormy Saxophone、$47 Esaka Forever、$48 Cool Jam等。
- KOF98公开玩法资料记录：选完出场顺序、Round开始前，默认使用挑战方第1名角色曲；按住B选第2名；按住C选第3名。另有特定人物/队伍组合优先的特殊曲。来源：https://readonly.wiki/w/%EB%8D%94%20킹%20오브%20파이터즈%20%2798 与 https://m.namu.moe/w/더%20킹%20오브%20파이터즈%20'98 。这些是公开二手资料，当前改版P1/P2是否保留此逻辑仍待静态/动态验证。
- KOF98UM Wiki另记CPU/乱入方首发角色决定舞台BGM、VS以首发局音乐持续；该页面针对UM，不直接外推为本修改版原版ROM证据。https://w.atwiki.jp/kof98um/pages/12.html

## 2. 代表例：Japan Stage
- 选择/进入Japan Stage时，$51是“Japan Stage Introduction SE”短音效提示。
- 实际整场战斗音乐不是由Japan Stage ID=7（或任何地图ID）单独固定决定，而由当前模式的队伍/首发角色选曲规则决定。
- 因此在Japan Stage上，可能听到主角队Esaka?，也可能听到其他队伍/个人主题；地图视觉和战斗曲是两个独立选择维度。
- 这也解释了为什么不能把“地图7 BGM”直接当作一条stage_id->bgm_id映射。

## 3. 对本项目两张新背景的简化建议
用户已要求一切从简，不做隐藏人物条件和特殊对决：
- 新音乐会背景：地图进入后，整场固定播放Resonant Objects。
- 新三神器背景：地图进入后，整场固定播放Fictitious or Real。
- 每场从第一局起播，换人及80秒回合转换不重启；播放到自然循环点循环；整场结束恢复游戏原胜利/结算音乐。
- 其他所有地图继续原有“队伍/角色曲”规则。
- 该策略是用户项目的目标设计，不是KOF98原版规则。需要在地图加载层把这两张自定义背景与固定曲目绑定，而不是尝试把所有原地图改成地图固定曲。

## 4. 当前ROM的下一步只读分析
已读取kof98(4).zip关键P1/P2/M1/V成员；P1=1MiB、P2=4MiB，M1 CRC A416260E，V1-V4 CRC匹配历史ECK组。仅文件身份确认，尚未反汇编当前P1/P2的舞台装载路径。
下一步选Japan Stage作为代表样本：
1. 从当前P1/P2定位stage列表/选择/随机分配及stage ID写入点。
2. 追踪舞台入场命令（公开表候选$51）及其发送函数。
3. 单独追踪战斗开始前角色顺序选曲逻辑，找出实际传给M1的音乐命令（公开表候选$30等）。
4. 追踪回合转换、换人、KO及胜利流程，确认是否重发BGM命令。
5. 对M1现有音乐引擎，利用公开音序/寄存器仿真路径导出FM+SSG+ADPCM-A完整曲目，不能直接把V1-V4拼成WAV。
6. 对当前改版验证上述规则与原版公开资料一致后，再设计两张新地图的最小覆盖逻辑。
当前尚未取得当前P1/P2的舞台ID写入地址或动态跟踪；不能宣称Japan Stage的ROM内路径已经追到。

## 5. 决策
研究重点从“每个Stage ID有哪首BGM”修正为“地图入场cue + 队伍/角色选曲 + 整场音乐生命周期”三层。
不需要再让用户提供Stage ID；Japan Stage只是代表样本。下轮直接在当前附件P1/P2上追踪代表样本。
当前：已完成公开规则与曲目表对照；当前P1/P2具体汇编路径及MAME/Kawaks运行跟踪仍未完成。ROM修改0，候选ROM0，Codex调用0。
