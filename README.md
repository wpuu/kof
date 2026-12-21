# KOF98 ROM 修改档案

本仓库用于 KOF98 改版 ROM 的需求、分析、修改记录和验收证据。不得提交完整 ROM、原版游戏资源、BIOS、个人路径、私有链接或凭据。

## 游戏战斗系统分析

[版边推挤与连段分析案例](docs/frame-evidence-v1.md) · [逐帧数据集与校验清单](https://github.com/wpuu/kof/releases/tag/frame-evidence-v1) · [招式数据页](https://wpuu.github.io/kof/)

当同一套连段交换玩家位置后少打一段，怎样区分正常换边、身体推挤和攻击落空？案例从一次换边和一次实际扣血入手，说明怎样阅读双方的位置、朝向与命中记录。

## 当前活动美术交付：KOF98-006 三根条 V1.4

本轮范围严格限定为用户指定的三根条：
1. 生命血条（绿/黄、受击残影、低生命红框、1%可视标记、9条10%刻度及强化50%刻度）。
2. 破防槽（蓝）。
3. 防御槽（青）。

- [V1.4三根条PNG素材目录](design/kof98-006-three-bars-v1.4/)
- [生命血条PNG](design/kof98-006-three-bars-v1.4/sprites/health_full_green_105x9.png)
- [蓝色破防槽PNG](design/kof98-006-three-bars-v1.4/sprites/break_gauge_blue_full_44x6.png)
- [青色防御槽PNG](design/kof98-006-three-bars-v1.4/sprites/defense_gauge_cyan_full_44x6.png)
- [V1.4素材说明](design/kof98-006-three-bars-v1.4/README.md)
- [V1.4素材Manifest](design/kof98-006-three-bars-v1.4/manifest.json)
- [V1.4交付记录](docs/2026-12-11-kof98-006-three-bars-v1.4.md)

本地会话附件另提供完整分层素材与16色索引PNG包：`KOF98-006-Three-Bars-v1.4.zip`。GitHub已提交6个实际RGBA PNG状态素材，非仅文档占位。

不包含头像、计时器、整套HUD或额外装饰面板。严格沿用生命框105×9、生命填充101×5、副槽框44×6、副槽填充40×2。

素材PNG是独立美术素材，不是ROM补丁或已验证Neo Geo C-ROM数据。当前未修改ROM、未生成ROM候选、未运行Kawaks。蓝色破防槽和青色防御槽按本轮参考图提供；它们与既有ROM状态/紫色副槽定稿的对应关系尚未变更，须单独核实。

## KOF98-007 机械钟楼 BOSS 场景 V20（美术已批准）

- [完整双图层美术及四相位素材 ZIP](design/kof98-007-clocktower-v20-approved-art.zip)
- [V20 用户批准、动画冻结及植入边界](docs/2026-12-11-kof98-007-clocktower-v20-approved.md)

天空及远景不设自身动画，只保留部分齿轮和全部五处蒸汽的局部四相位运动。固定镜头其余区域保持逐像素不变。实际运行视差、色板及 ROM 图块分配尚需本地核验；未修改 ROM。

## ROM基线与其他任务

- [当前基线与冻结要求](docs/BASELINE.md)
- [问题与分析记录](docs/ISSUES.md)
- [验收标准](docs/VALIDATION.md)
- [变更日志](docs/CHANGELOG.md)
- [工作约束](AGENTS.md)

所有ROM修改仍须以用户指定的本地kof98.zip完整SHA-256为唯一基线，记录成员、偏移、前后校验值及测试证据；未实测不得标记通过。
