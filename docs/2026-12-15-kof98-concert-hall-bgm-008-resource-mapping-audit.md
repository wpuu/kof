# KOF98-CONCERT-HALL-BGM-008｜原版音频资源映射实证核查
日期：2026-12-15。继承 BGM-007。目标仍为音乐会 Resonant Objects 与三神器 Fictitious or Real 原曲，两者背景已经选定；三神器已有图，不重新找图。竞技场及海滨排除，Neon Encore 历史备选不替代原曲。仅研究，不施工、不要求上传 ROM、不使用 Codex、不修改主包/主分支。

## 本轮新增实证：社区索引表成功只读访问
公开来源入口 https://gamebanana.com/tools/8707 及其中的原始索引 https://docs.google.com/spreadsheets/d/1ShNbP_8RjovOxnbf4YO8u2_kC_Tylhqq1SVl-Lk9ses/edit#gid=1296089359 。网页直接访问失败后，使用 Google Drive/Sheets 只读接口成功取得标题 KOFXV Sound Mappings、30个工作表的元数据，并读取下列范围。连接器报告修改时间 2026-11-22T12:44:13.286Z；未编辑或复制源表。
| 工作表 | sheetId | 实读范围 | 结果 |
|---|---:|---|---|
| Overview | 1296089359 | A1:Z80（实际返回42行） | 工具和路径说明，不含两首曲目的映射 |
| Sheet28 | 1781114343 | A1:Z1000 | 空 |
| orange_launch/d15 | 1023148111 | A1:G1081、H1:AA1081 | A:G实际返回623行；三神器英文命中系 Elisabeth 对 Chizuru 胜利语音，不是BGM；无目标曲名 |
| launch_gallery | 0 | A1:F4309 | 实际返回3309行；字段为 FMOD_ORD/BNK_ORD/BNK_ID/FILENAME/CHARA/DESCRIPTION，Orochi team 命中为角色招式/语音，不是BGM；G:AK未全扫 |
| orange_djs_bgm | 515401841 | D1:G783、H1:AB783 | D:G实际返回396行；字段FILENAME/TITLE/TRACK/DESCRIPTION；无目标曲名，旧曲 The Origin Of Mind 及 Medley -The Earth of Raging Flames 是其他曲目 |
| day1 | 23766766 | A1:D1000、E1:AA1000 | A:D实际返回415行；未检出目标曲名 |
检索条件包括 Resonant、Fictitious（含部分拼写变体）、Sacred Treasures、Team Orochi、Orochi Team、三神器、三種の神器、大蛇队、オロチチーム、BGM/music/soundtrack 等。仅针对相关表与列，不声称穷尽全部30个表或全部未知编号文件。旧索引中存在未命名资源及未确认条目，未命中不证明文件不存在。两首资源编号、循环采样点与事件仍未知。

## 新的替代入口
- 2023-10 的 Gildor 论坛第2页 https://www.gildor.org/smf/index.php?topic=8114.15 ：研究者报告解包到2.10仍未发现 XV BGM；回复提出 UE 原生资源亦可能存放音频。这是待查假设，不是已经证明具体存储位置。
- 2022-02 论坛第1页 https://www.gildor.org/smf/index.php?topic=8114.0 说明 WwiseAudio/Windows 的 PCK 提取路线，但不证明指定曲目在 orange_launch.pck。
- SNK 开发技术演讲报道 https://cgworld.jp/article/202212-uefestw-kof.html 支持 UE4 与 Wwise 的总体技术架构，不能推出两首曲目的资源容器。
- https://gamebanana.com/sounds/59733 的1.3版公告称146首替换音乐改为循环而非整首重播；是历史曲目替换案例，非原版两首循环点证据。
- https://mugenfreeforall.com/topic/47510-some-game-soundrips/page/2/ 社区说明缺少名称引用文件导致 WEM/BNK 多为数字名；不能只依赖文件名搜索。
- SNK 的 DJ Station 官方说明 https://www.snk-corp.co.jp/webmanual/kofxv/en/gamemode5.php 区分音乐试听与场景自定义，剧情模式不使用自定义。试听视频时间不能代替战斗事件。

## 下一阶段裁决
公开网页、社区索引与相关修改案例已查到可操作边界；不建议继续无止境搜索同一曲名。未查到真实WEM/UE音频ID及loop start/end。不得用OST曲序11/15代替Wwise ID。
1. 最高保真路线：合法可用的 XV 游戏资源（而非用户的98 ROM）中只读核对版本、资源清单、音频事件/表、WEM或UE音频资源及循环/调度数据。先读取索引和元数据，不进行游戏修改；实际资源不可用时暂停。
2. 替代路线：合法原版无损音源可进行只读波形、节拍及长窗口重复相关分析，识别候选自然循环。若只有原声发行版而没有游戏元数据，结果标记为自定义移植循环候选，不能冒称真实游戏循环点；不得擅自删独特乐句。
3. 如果以上输入均不可用，保留BGM-007容量模型与BGM-006的ADPCM-B优先路线；不虚构时间戳，不强行减半，不另写通用工具。
4. 可以另行调查Kawaks已有高音质BGM改版实证，但不能替代指定修改版驱动测试。实际ROM适配仍HOLD。公开GitHub仅保存研究和来源，未下载/编码/上传两首原曲。
本轮：源表只读核查完成，实际资源映射及循环点未取得；主包修改0，候选ROM0，Codex调用0，新背景0。
