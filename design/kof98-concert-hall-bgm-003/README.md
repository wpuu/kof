# KOF98-CONCERT-HALL-BGM-003｜循环控制验证与实际ROM接入阻塞

- 历史四份 ROM 附件原始字节恢复失败；历史只读证据包恢复成功但仅含报告。Drive 精确文件名查询无结果。未以其他同名 ROM 代替主包。
- 原始 Neon Encore ADPCM-A 样本字节保持不变，修订独立 VGM 每轮结束状态清除与重触发，增加等待 5 个 VGM 时钟采样。
- 单声道功能模型测试：两种极端初相位各三轮完整解码通过；每轮 888832 samples，非零 887634，PCM 哈希一致；结束状态及地址边界检查通过。此模型不是完整 YM2610/Z80/Kawaks 模拟器。
- 真实地图 BGM 命令、音频驱动、地址及空闲空间仍未取得证据。ROM 适配 HOLD，ROM 修改 0；未用 Codex；保持专项分支。

[实际循环修订 VGM、测试源码、真实执行结果和完整说明](KOF98-CONCERT-HALL-BGM-003-loop-audit.zip)

ZIP 364741 bytes；SHA-256 `f7899018e042472356ed66dad365aa03ec3a3a1f0b7d1d7d29fe664a68198718`。
