# BGM-017｜日本地图音乐调用追踪：当前ROM静态预分析

日期：2026-12-18。用户指定继续追踪日本地图实际音乐调用；“Stage ID=7”仅为举例，不代表目标地图编号。当前附件为 /mnt/data/kof98(4).zip，SHA-256 18743921335e8f1103dbe9af8171fe683eacd72ba0fa3483031da2936b32ad49。仅研究，不施工、不使用Codex、不修改ROM/主包/模拟器。

## 1. 已核对当前ROM
当前ZIP含18个成员。P1=1MiB、P2=4MiB、M1=256KiB、V1-V4各4MiB。当前关键文件CRC32：P1 4a42fcd4、P2 ef032fb5、M1 a416260e、V1 93804bfe、V2 77acfcae、V3 33b1e408、V4 50c82369。M1/V1-V4与此前ECK历史声音组匹配，P1/P2为当前ROM代码身份。只读解压至隔离工作区，未修改。
## 2. 日本地图在原版的音乐身份
- MAME 0.289公开VGM目录 https://data.spludlow.co.uk/mame/software/vgmplay/kof98 将日志条目007标为“Japan (Japan Stage Introduction SE)”；日志目录有45条、芯片YM2610。该条目证明日本地图有独立入场cue记录，不等于整场战斗BGM。
- BridgeM1曲目命令表 https://github.com/Fujix1/BridgeM1/blob/7bd429f7e73c9b3680238074e36b2766973d0b1e/lists/en/kof98.lst 将$51列为“Japan (Japan Stage Intro)”。持续战斗曲另列为队伍/角色曲，如$30、$31、$32、$37、$38、$41等。
- 原版玩法资料 https://neo-geo.com/wiki/index.php?title=The_King_of_Fighters_%2798 说明普通Stage在Team/Single模式随机，Versus模式可选择；仅中Boss和最终Boss有固定关联Stage。说明地图选择和战斗曲目不是一对一关系。
- 官方手册的Stage Select说明 https://www.gamingalexandria.com/highquality/neogeo/King%20of%20Fighters%20%2798%2C%20The/King%20of%20Fighters%20%2798%2C%20The%20-%20Manual.pdf#page=20 说明可在Team VS/Single VS中打开舞台选择。
- SNK官方原声曲目列表/Spotify也把Japan作为独立“Japan Stage Introduction SE”，与队伍主题曲分列：https://www.snk-corp.co.jp/us/games/kof-xv/soundtrack.pdf? ；KOF98原声目录 https://music.apple.com/us/album/the-king-of-fighters-98-original-soundtrack/1142071590 。
因此代表样本的正确结构是：日本地图入场cue（公开命令候选$51）+本场比赛独立选出的队伍/角色战斗BGM+胜利/结算音乐。$51不是持续战斗BGM命令。
## 3. 当前P1/P2实际调用链状态（重要：尚未完成）
- 已确认当前P1/P2原始字节存在且校验已记录。
- 初步查看68k程序时发现P1包含对Neo Geo声音通信地址$320000/$320001的访问，及多处A5相对RAM引用；但尚未建立可审计的完整反汇编/控制流。
- 已尝试从公开RAM map的stage/backdrop字段（例如$10A7EA、$10A7F1）反查P1/P2引用。字段地址在当前ROM的引用方式可能经基址寄存器/间接表，简单绝对长地址搜索没有找到直接引用，不能因此断言字段未用。
- 尚未确认当前ROM中Japan Stage实际stage ID、舞台装载函数、发送$51的68k调用点、战斗音乐选择调用点，以及换人/回合/胜利时的重发/停止行为。
- 因此当前结果是“公开原版规则 + 当前ROM文件身份及部分代码定位”，不是“当前修改版ROM调用链追踪完成”。不虚构函数地址或Stage ID。
## 4. 下一步精确追踪方法
1. 对当前P1/P2采用完整M68K反汇编，识别stage select/随机舞台/VS舞台表及Stage ID写入点；特别跟踪RAM stage/backdrop字段，不靠原版地址猜测。
2. 以声音通信寄存器写入$320000/$320001为锚点，识别68k向Z80发送命令的实际包装函数和调用者。
3. 搜索并追踪公开音乐命令$51的发出路径，判断其调用时机是舞台载入、Round 1还是每局重发。
4. 单独追踪战斗曲命令（$30-$48等）的选择规则及音乐选择按键/首发角色输入。
5. 追踪Round结束、换人、下一局、KO、比赛胜利/失败时是否再次发送BGM、stop或result命令。
6. 最后再用当前M1对应的声音驱动逻辑复现该地图音乐。完整导出需FM+SSG+ADPCM-A混合，不是直接把V1-V4拼成音频。
## 5. 对两张新背景的简化目标保持不变
音乐会地图：整场固定Resonant Objects；三神器钟楼：整场固定Fictitious or Real；第一局开始播放，换人及80秒回合转换不重启，比赛结束后恢复原胜利/结算音乐。其他地图保持原逻辑。该为用户目标方案，不是已实现行为。
## 状态
当前ROM关键成员校验完成；日本Stage的公开入场cue及“地图与战斗BGM分离”已确认；当前P1/P2完整实际调用链未完成；日本地图完整音频未导出。ROM修改0，候选ROM0，Codex调用0。
