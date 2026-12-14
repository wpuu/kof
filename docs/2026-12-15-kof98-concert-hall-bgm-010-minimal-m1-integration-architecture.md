# KOF98-CONCERT-HALL-BGM-010｜保留现有 M1 的最小 ADPCM-B 接入架构
日期：2026-12-15。继承009。仅研究，不施工、不使用Codex、不要求上传ROM、不修改主包、主分支或模拟器。音乐会 Resonant Objects 与三神器 Fictitious or Real 均为已选定的KOF XV原曲，背景均已有；竞技场、海滨排除。Neon Encore 保留历史备选，不替代原曲。

## 1. 重新核证来源与可迁移边界
- ZinTricK 作者原始发布 https://www.arcade-projects.com/threads/gin-trick-mvs-complete-cd-audio-porting-release.37782/ ：保留原CD声音驱动，针对卡带调整音效页和槽；音效V1，音乐后置V2-V4；报告实体测试。Crossed Swords II 作者发布 https://www.arcade-projects.com/threads/crossed-sword-ii-mvs-full-cd-audio-stage2-release.37356/ ：后续版本保留原CD驱动、立体声音效和FM，以音效后的可用区域安置音乐；并发现FM jingle乐器分配问题。后者本轮直接页面打开失败，但搜索索引返回作者发布正文。均没有取得源码、补丁或实际ROM字节，不把其播放实现、采样率或地址推定为ADPCM-B。借鉴最小改动和音效保留思想，不复制其代码或布局。
- Neo Geo CD不能使用ADPCM-B；原版KOF98社区档案签名为 Sound Driver(ROM)Ver 1.7 98/06/16 To SNK，而两个参考案例属于ADK CD驱动系列。见 https://wiki.neogeodev.org/index.php/Sound_drivers_list 与 https://wiki.neogeodev.org/index.php/YM2610 。实际修改版M1 CRC不同，内部版本及格式仍需实证。
- 已发现原版KOF98的公开VGM日志目录（不是实际修改版轨迹）：https://data.spludlow.co.uk/mame/software/vgmplay/kof98 。目录证明存在可参考的YM2610记录，包括原版战斗音乐。未下载、解码、分析日志，因此不能推断原版或修改版B声道是否空闲。
- 平台资料： https://wiki.neogeodev.org/index.php/68k/Z80_communication （单字节命令、NMI、应答及BIOS 01/02/03）、https://wiki.neogeodev.org/index.php/Z80_bankswitching （固定32KiB、银行窗口与2KiB RAM）、https://wiki.neogeodev.org/index.php/Z80/YM2610_interface （端口与写入时序）、https://wiki.neogeodev.org/index.php/ADPCM （B寄存器、256字节对齐、共享结束状态）。通用驱动 https://github.com/freem/freemlib-neogeo/blob/master/src_z80/sounddrv.asm 和 https://github.com/eaglesoftware777/neogeosdk/blob/main/sound/SOUND_DRIVER_GUIDE.txt 可作职责拆分参考，不证明KOF98具有相同命令、地址、队列或寄存器写入函数。具体To SNK逆向子页访问失败。
- YMFM源码 https://github.com/aaronsgiles/ymfm/blob/main/src/ymfm_adpcm.cpp 与 https://raw.githubusercontent.com/aaronsgiles/ymfm/main/src/ymfm_opn.cpp （ym2610::write_data，read_status_hi）表明B循环/结束处理与A/B结束标志掩码共用机制。后者0x1C写入同时改变可见标志掩码并清对应状态。该源码是现代模拟器参考，不是Kawaks实现。

## 2. 推荐架构（按证据选择，不预定地址）
层级A：优先判断当前M1是否已有可用ADPCM-B长样本、独立曲目/样本表与循环控制。若能通过原生记录和选择表实现，仅新增2条曲目记录、必要数据和对应路由，复用原播放/停止/淡出。不得复用未核实的ID或直接替换被其他场景引用的曲目。
层级B：若B硬件可用但原驱动无适合的长音乐接口，在已经证实的正常音乐命令分派入口增加极窄的2首曲目分支；其他命令原样返回原逻辑。复用原YM写入包装及已有节拍/主循环服务；新增最小B播放器、两条描述记录、曲目状态和所有权。原NMI、应答、队列、IRQ入口、A声道分配、FM/SSG、音效优先级、初始化规则保留。不得新增忙等待整首音乐或按采样逐字节由Z80搬运。优先保持M1历史长度256KiB、V1-V4总16MiB及图形成员不变；仅使用证实未被引用的区域，不能以0/FF或压缩率判空。Z80只有2KiB工作RAM，M1容量并非可直接寻址容量，新增状态和代码/表必须实证可放置并保护银行切换及栈。
层级C：只有确实需按地图独立选曲、旧命令被多个场景复用且现有路由不能区分时，才建议P区最小音乐选择改动。先确认音乐会/三神器实际地图ID、队伍/人物/特殊对决优先级，原曲命令是否被共用；不假定按地图选曲，不擅自分配命令ID或改原战斗逻辑。如果既有规则不能无损接入，HOLD。

## 3. B声道所有权和生命周期
- 状态模型（逻辑名非实际内存地址）：LEGACY / INTRO / LOOP / FADING / STOPPED。每个新曲目记录包含经证实的资源区、引子可选、循环段、实际采样率/Delta-N、音量/声像及授权触发条件。曲目和场景绑定由现有选择规则确定，不另外改图。
- 进入新音乐场景时，沿原有音乐停止机制结束应停止的音乐层；不得将全部声音静音，须区分旧曲与正在播放的语音/招式。先验证旧曲可能同时使用FM/SSG/A/B，不能仅停止某一音源。重复发相同音乐命令按基线行为处理，不无条件重启。
- B仅一个声道；必须核查旧B是否承担BGM乐器、语音或特殊音效、哪些逻辑会无条件清B状态或重写音量。若目标场景原B只为要替换的旧曲服务，则可受控取得所有权；若原B还有必保音效，没有证明安全的互斥/原优先级处理，就停止方案。硬件不能同时播放BGM与另一个B样本，暂停后恢复原ADPCM解码状态也不能假定可行；不自动将原B音效降为A，不整体屏蔽旧B写入。
- 播放器负责B样本地址/Delta-N/输出音量/Start/Repeat/Reset；使用原写入序列和临界区策略，不直接从NMI/IRQ同时访问YM寄存器。B在Z80端口4/5，A在6/7；状态通过端口6读取。B有关寄存器0x10-0x15、0x19-0x1B；共享EOS掩码0x1C。写0x1C不能简单写常量0x80再0x00：可能改变原A标志掩码；必须沿原驱动的状态保存/写入仲裁处理，保证A状态和原清除时序。B端口选择与寄存器号不能混淆。用现成时序函数，保留定时器及中断开销边界。
- 若确证全段可自然重复，优先硬件Repeat，避免每轮Z80重新触发。若确证一次引子+循环，通过非阻塞服务在引子结束后启动独立循环段，处理旧EOS、场景切换竞态、对齐和实际解码复位接缝。不要假定硬件在Repeat时会每轮触发EOS，或把其当作定时中断。分段切换可能有空隙，必须比较实际游戏输出；若不能保真则采用其他经批准的循环方式，不任意剪歌。
- 结束、淡出、旧曲回归、进入其他地图、KO/胜利、下一回合、暂停/恢复、软复位、插币/片头/卡槽切换均服从原有生命周期。BIOS 0x01/0x02/0x03 及握手不能截获改义。仅在确证必要时接入停止/淡出分支，不改公共系统命令定义。失败回退原曲，不丢语音；若B/空间/驱动门槛未满足不产出ROM候选。

## 4. 容量与验收边界
历史修改版V区16MiB总容量不是空闲。需静态引用图+动态访问范围确认；不得删除旧音乐或音效来满足目标，除非另获用户明确批准；禁止V5扩容作为默认方案。两首原曲实际循环未知，继承005–008方案，优先保留自然音乐结构并比较44.1/32/24kHz。记录分段起止（ROM地址256字节对齐、逻辑排他终点与寄存器含末块之差）、回放速率、真实占用及边界，无证据不填具体地址。M1代码/表/工作RAM开销本轮无法可信估算，不承诺修改字节数。

实施门槛（均未执行）：P0 只读确认指定Kawaks版本与独立ADPCM-B测试结果、共享V映射；P1 只读基线现行M1/P及B寄存器/音乐命令/声道占用追踪，确认安全空间与命令生命周期；P2 选择A/B/C最小路线并验证原音源自然循环、解码与混音；P3 如获施工批准，在隔离候选中先验证一首，再验证第二首，比较旧场景命令和YM寄存器事件、原音效PCM/音量/声像、输入响应/实际游戏帧、正常开机/复位、反复切歌/KO/下一回合、两首完整循环至少3次、保存/恢复（若支持）。主包不覆盖，其他成员差分必须可解释。原曲和他人ROM不公开分发。

阶段结论：最小M1接入的架构研究完成，实际当前M1、B占用、可用空间、Kawaks及真实曲目循环仍HOLD。未下载音频或ROM，未运行案例，未编码、编译、生成补丁；主ROM修改0，候选ROM0，Codex调用0，新图0。当前方向与已冻结背景及原曲一致。
