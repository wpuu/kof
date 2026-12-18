# BGM-018｜KOF XV动态音乐机制核实与KOF98改版简化方案

日期：2026-12-18。承接BGM-017。只研究，不施工、不使用Codex、不修改ROM。目标素材为用户已上传的Resonant Objects与Fictitious or Real两首MP3；音乐会地图和三神器钟楼背景已确定。

## 1. KOF XV普通战斗与Re-Verse必须区分
### 官方声音开发访谈（Fami通）
https://www.famitsu.com/matome/kof-xv/interview08.html
访谈中的SNK声音程序员新纳明确说：Re-Verse战斗的“Re Verse - 1st -”至“Re Verse - 3rd -”会随着玩家每次落败而逐步改变曲调，玩家越陷入劣势，紧张感越高；开发者将其称为互动音乐。采访旁的说明明确写Re-Verse战中玩家被KO并换人时音乐变化。
因此，Re-Verse采用三阶段动态配乐；不是简单整首音乐继续，也不是随机换歌。
### 普通战斗
SNK官方DJ Station手册：https://www.snk-corp.co.jp/webmanual/kofxv/en/gamemode5.php 允许为各个Stage设置播放音乐；在线Battle Settings也能分别设置Team/Single battle音乐：https://www.snk-corp.co.jp/webmanual/kofxv/en/online8.php 。这证明普通模式是舞台/战斗配置选定音乐，不能把Re-Verse三阶段机制泛化为所有普通Team Battle。
Fami通访谈还说明普通队伍音乐以团队身份为创作主题；三神器队Fictitious or Real是因为京、庵、千鹤三人无法由单一角色代表才创作的团队主题。
### 官方OST
Apple Music官方原声目录可确认曲目分别存在：
https://music.apple.com/us/album/the-king-of-fighters-xv-original-sound-track/1633957179
其中Re Verse -Edit为6:29，单曲 Re Verse 1st/2nd/3rd在游戏DJ Station录音索引中分别出现。非官方DJ Station录音索引 https://www.youtube.com/watch?v=ze8HYWnkoVI 标注Re Verse 1st 56:23、2nd 58:40、3rd 1:02:21；这只是章节时间索引，不是官方精确循环/过渡元数据。
结论：普通KOF15战斗是舞台/配置音乐；Re-Verse才是KO后按阶段改变音乐的特例。此前将KOF15普通换人一概描述为自动切换，现明确更正。

## 2. KOF98本身可参考的普通Team Battle行为
公开玩家讨论认为传统KOF Team Battle通常一首BGM贯穿整场3v3对战；该来源属于社区经验而非官方代码证据：https://selectbutton.net/t/simple-2000-series-vol-81-the-king-of-fighters-xv/128?page=55 。KOF98命令表区分舞台Intro cue（日本$51）和队伍/人物战斗BGM。当前修改版P1/P2的实际Round transition命令仍未追踪完成。
所以不能把Re-Verse特殊动态音乐直接说成KOF98原有逻辑。它是一个可借鉴的设计模式。

## 3. 对用户两首MP3的实测元数据
当前附件实际读取：
- Resonant Objects (オロチチーム)_128k.mp3：294.240秒，MP3，48,000Hz，双声道，128,000bps。
- Fictitious or Real (三神器チーム)_128k.mp3：257.352秒，MP3，48,000Hz，双声道，128,000bps。
注意两首文件为有损128kbps MP3，不是无损母带。此前历史对话把它们叫“无损/48kHz”不准确：48kHz只是采样率，不等于无损。没有执行精确音乐段落/相位/采样循环分析，先前宣称约133秒/109秒的循环候选无可复核证据，不应使用。
## 4. 推荐KOF98改版方案：借鉴Re-Verse但简化
用户关切：换人时如果旧段还在高潮，直接续播显得突兀。故建议不采用整场单一长曲无限连续作为最终设计，也不按80秒机械切割。
为每张新地图设计三段递进式音乐状态：
- A：第一位角色/本场开局，选用原曲引子+第一段完整乐句；
- B：首个角色被KO、下一位角色入场时切换至第二段（新段必须有短过渡/明确强拍起点）；
- C：第二次角色被KO、最后一位角色入场时切换至第三段高潮段。
若比赛超过3位角色/存在多场对战：C阶段保持循环或在C内部安排自然小循环，不继续增加状态。比赛提前结束时立即进入原版Win/Result音乐，不等待段落播放完。
该状态推进按“角色KO/下一位角色实际入场”事件触发，而不是按80秒倒计时触发。超时若不换人则音乐状态不变；若KO导致换人则切换。这样可避免时间结束但未发生换人时误切音乐。
两首曲各自有A/B/C三段；三神器不绑定具体人物，不做京/庵/千鹤专属分支。地图进入时选择相应曲目组。其他地图保持原版。
这是借鉴KOF XV Re-Verse“落败阶段变化”的简化自定义方案，不是KOF XV普通战斗的既有行为，也未验证KOF98的原始逻辑。
## 5. 素材制作原则
不能只把长曲按固定秒数切成3份。应先分析每首原曲完整编曲、节拍、小节、乐句、段落能量及结尾：
1. A段保留引子和第一个完整音乐主题；
2. B段从自然乐句/节拍强拍开始，避免重复前奏；
3. C段取能量和编曲高潮，末尾设计可循环尾/收束；
4. 各段开头需要音乐上可独立入场，切换时不产生半拍/和弦断裂；
5. 如果原曲结构不适合三段，则优先两段（开场/高潮）或A/B/C中的某段共享，不强制三等分；
6. 先以用户MP3作结构参考；最终ROM编码若追求音质，建议取得合法无损WAV/FLAC母带，当前128kbps MP3转ADPCM-B属于有损转有损。
## 6. 需研究的M1最小逻辑
地图加载时设置music_set=concert或sacred_treasures；每场开始state=0；实际KO/下一位角色登场事件递增至1/2；状态改变时停止当前段并在下一音乐边界/入场强拍启动下一段；重复同一事件不重复递增；比赛结束触发原版胜利曲并清除自定义状态；下一场重新A。对局中途退出/重开、玩家获胜、败北、超时平局、CPU vs/PvP都要定义清理。
注意：Neo Geo M1音序音乐由FM/SSG/ADPCM-A合成，原版ADPCM-B播放路径公开分析认为不可达。若用整曲录音/ADPCM-B，必须新增独立播放器和分段数据；也可研究把A/B/C做成原M1序列音乐改编，但这不保留原录音音色。实际P1/P2换人事件和当前M1命令时序尚未追踪。
## 7. 本轮裁决
- KOF XV普通Team Battle：舞台/设置指定音乐，不应误称KO必切歌。
- KOF XV Re-Verse：官方确认每次玩家被KO后，音乐按1st→2nd→3rd阶段变化，是最相关的动态音乐参考。
- KOF98两张新地图：建议A/B/C按角色KO/替补入场事件推进，第三阶段保持/循环；比赛结束切回胜利音乐。比整场连续一首或每80秒切段更贴近用户关注的换人节奏。
- 当前MP3元数据已核验；精确乐句边界、A/B/C剪辑点未分析；音源是128kbps有损。
- 未剪辑/转码/导出；未施工、未使用Codex、未修改ROM、未要求上传ROM。已沿BGM分支保存本报告并回读验证。
