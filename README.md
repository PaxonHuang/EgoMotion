# EgoMotion

EgoMotion 维护人体手部运动及触觉数据的跨仓架构、研发决策和证据入口，覆盖真实采集、标定、同步、标准化与离线回放。固件、主机软件及测试由 [EgoGlove](https://github.com/PaxonHuang/EgoGlove) 维护。

## 当前研发入口

- [Data-First 项目状态](https://github.com/PaxonHuang/EgoMotion/blob/research/data-first-architecture-20261124/docs/STATUS.md) 记录 ADR-004 Demo2B 各线进展、证据和停点。
- [Data-First 工作区索引](https://github.com/PaxonHuang/EgoMotion/blob/research/data-first-architecture-20261124/docs/WORKSPACE-INDEX.md) 定位实现工作树、资料及归档。
- [EgoGlove 实现交接](https://github.com/PaxonHuang/EgoGlove/blob/research/data-first-architecture-20261124/HANDOFF.md) 提供执行入口和各批次验证边界。

Demo2B 当前通过独立批次推进双目与相机 IMU、局部 VIO 和触觉台架。代码、台架、离线回放和实机资格分别取证。Demo1 与 Demo2A 的演示记录从 EgoGlove 文档入口查阅。

## 仓库分工

| 仓库 | 职责 |
| --- | --- |
| EgoMotion | 跨仓状态、ADR、研究及数据契约 |
| [EgoGlove](https://github.com/PaxonHuang/EgoGlove) | 固件、主机软件、工具、实现测试 |
| BP（独立私有仓） | 商业计划与对接材料 |

[仓库拓扑 ADR](docs/ADR-001-repository-topology.md)记录分工依据，[协作指南](AGENTS.md)说明维护流程。
