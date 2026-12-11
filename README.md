# KOF98 ROM 修改档案

本仓库用于 KOF98 改版 ROM 的需求、分析、修改记录和验收证据。不得提交完整 ROM、原版游戏资源、BIOS、个人路径、私有链接或凭据。经用户明确要求的原创/参考图提取 HUD 设计候选素材可以存放在 `design/`，但不能混入原版人物头像、原版游戏图块或 ROM 二进制。

## 当前活动设计工作

**KOF98-006 HUD 美术资产包 V1.2**：已按用户提供的 HUD 效果图拆分成独立素材，并按仓库冻结尺寸生成 native-fit PNG 与 16 色索引 PNG 草稿。

- [HUD Assets V1.2 说明与限制](docs/2026-12-11-kof98-006-hud-assets-v1.2.md)
- [HUD Assets V1.2 使用说明](design/kof98-006-hud-assets-v1.2/README.md)
- [HUD Assets V1.2 清单](design/kof98-006-hud-assets-v1.2/manifest.json)

完整 ZIP 作为本次会话交付附件提供；GitHub 当前保存说明、manifest 与布局规范。ZIP 二进制尚未写入仓库，不能将上述目录误认为已经包含PNG素材本体。

该包不是可直接替换的 ROM ZIP；未生成 C-ROM 位平面二进制，未修改 ROM，未运行 Kawaks。蓝/青/紫槽位与生命方向的差异均在说明中保留为待核对项。

## ROM 基线与其他任务

- [当前基线与冻结要求](docs/BASELINE.md)
- [问题与分析记录](docs/ISSUES.md)
- [验收标准](docs/VALIDATION.md)
- [变更日志](docs/CHANGELOG.md)
- [工作约束](AGENTS.md)

所有 ROM 修改仍须以用户指定的本地 kof98.zip 完整 SHA-256 为唯一基线，记录成员、偏移、前后校验值及测试证据；未实测不得标记通过。
