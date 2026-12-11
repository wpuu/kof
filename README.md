# KOF98 ROM 修改档案

本仓库用于 KOF98 改版 ROM 的需求、分析、修改记录和验收证据。不得提交完整 ROM、原版游戏资源、BIOS、个人路径、私有链接或凭据。

## 当前活动美术交付：KOF98-006 三根条 V1.3

本轮范围严格限定为用户指定的三根条：
1. 生命血条（绿/黄、受击残影、低生命红框、1%可视标记、10%刻度）。
2. 破防槽（蓝）。
3. 防御槽（青）。

- [GitHub三根条PNG素材ZIP](design/kof98-006-three-bars-v1.3.zip)：5个RGBA源PNG + 三条预览 + README/manifest。
- [V1.3交付说明](docs/2026-12-11-kof98-006-three-bars-v1.3.md)
- [素材清单](design/kof98-006-three-bars-v1.3/manifest.json)

本会话另交付完整16色索引素材包，含native与indexed PNG：
- `KOF98-006-Three-Bars-v1.3.zip`（本会话附件；SHA-256 e14c1196e979db37b513c1bd5a660da3e25556d50a3828f696f5bca7808be85d）。

不包含头像、计时器、整套HUD或额外装饰面板。严格沿用生命框105×9、生命填充101×5、副槽框44×6、副槽填充40×2。

素材ZIP是独立美术素材，不是ROM补丁或已验证Neo Geo C-ROM数据。当前未修改ROM、未生成ROM候选、未运行Kawaks。蓝色破防槽和青色防御槽按本轮参考图提供；它们与既有ROM状态/紫色副槽定稿的对应关系尚未变更，须单独核实。

## ROM基线与其他任务

- [当前基线与冻结要求](docs/BASELINE.md)
- [问题与分析记录](docs/ISSUES.md)
- [验收标准](docs/VALIDATION.md)
- [变更日志](docs/CHANGELOG.md)
- [工作约束](AGENTS.md)

所有ROM修改仍须以用户指定的本地kof98.zip完整SHA-256为唯一基线，记录成员、偏移、前后校验值及测试证据；未实测不得标记通过。
