# EgoMotion docs

跨仓真相源与决策记录。

| 文件 | 用途 | 状态 |
|---|---|---|
| `STATUS.md` | Source of Truth（Current/Planned/Proposed/Historical/Research/Deprecated） | CURRENT |
| `DOC_MATRIX.md` | 文档真相矩阵（路径/用途/状态/权威/版本/需更新/冲突） | CURRENT |
| [WORKSPACE-INDEX.md](WORKSPACE-INDEX.md) | Data-First 工作区、证据和交付包的定位入口 | CURRENT |
| [ADR-004-REVIEW-BACKLOG-20261201.md](ADR-004-REVIEW-BACKLOG-20261201.md) | 并行会话收尾的红队待办、依赖与关闭凭证 | REVIEW INPUT |
| `ADR-001-repository-topology.md` | 仓库拓扑冻结（EgoMotion 伞仓 + EgoGlove 实现仓） | FROZEN |
| `ADR-002-sensor-bus-topology.md` | 传感器总线拓扑（2×TCA9548A I2C baseline，NOT HW VERIFIED） | PROPOSED |

> ADR-001/ADR-002 内容与 EgoGlove 实现仓 `docs/superpowers/specs/adr/` 同源；本仓为伞仓级入口，实现仓为权威副本。复制时保留 provenance。
