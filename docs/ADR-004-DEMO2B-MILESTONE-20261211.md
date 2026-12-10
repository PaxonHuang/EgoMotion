# ADR-004 Demo2B 里程碑 · 2026-12-11

| 路线 | 当前证据与下一停点 |
| --- | --- |
| AFE R02 | 12 月 10 日嘉立创 PCB DFM 已生成并有风险项，SMT DFM 未勾选。停止改板及送单，红队复核同版 CAM、BOM 和 U28/U48 时序，再冻结为证据基线。 |
| AFE R03 | 双 MCU、双硬件 SPI + DMA 优先证伪，G071KBU6 / G431KBU6 待核。架构初审后从需求及 EasyEDA Pro V4 原理图开始，候选原理图和关键摆位回读后再布线。 |
| 16P FPC | ADR004-FPC-DP4x4-16P-R02-DORSAL 已通过嘉立创审单并制造，据操作者 5 片裸板预计 12 月 12 日到货。实物贴合、动态通断与剪切定位待验证。30P 留台架，MP/近端待首轮数据。 |
| WiReSens V2 | 12 月 10 日旧板换 U9 后，27 笔地址事务均 NACK，零有效扫描。新板最后证据为仍在装配。装配确认后先走空载稳定扫描，成功再用同官方固件、手型 FPC 和刺激对照。 |
| AR0234 VIO | 12 月 10 日独立回放覆盖 1623 对图像、16231 个 IMU tick。初始化和正常跟踪通过。物理时基、持续双目全遮挡、可重复回摆仍待验。 |

操作者已确认探头、TLV9064IDR、TMUX1208PWR、TMUX1136DGSR、ADS7042IDCUR、各转接板与标准砝码（100 g、50 g、2 × 20 g、10 g）到手并核实标签、仪器和料号。示波器补偿和限流源可用。Passive Matrix Fixture Rev 1.0 裸板已收货，尚未焊电阻、当前闲置。

Demo2B 首演双轨推进，最早稳定的触觉链与 AR0234 独立录制用于 2D 热图和 3D 轨迹。联动回放基于可核对时间轴，手部姿态进入展示前单独取证。按样品编号、版本、装配状态和指标保存结果，支撑 EVT/DVT/PVT。新录制复验通过后更新活动引用。

[五包入口](../../../../packages/handoff/adr004-demo2b-red-team-20261211/README.md) · [R03 提案](../../EgoGlove/openspec/changes/adr004-smart-afe-r03/proposal.md) · [WiReSens 回执](../../../../evidence/data-first/adr004-wiresens-u9-20261210/RESULT.md) · [VIO 独立实录](../../../../evidence/data-first/adr004-vio-20261203.lI9cDY/NEXT-INDEPENDENT-HANDOFF.md)
