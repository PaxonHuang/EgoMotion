# EgoMotion — Documentation Truth Matrix

> 日期：2026-08-19
> 跨仓文档索引/矩阵。状态值：CURRENT / PLANNED / PROPOSED / HISTORICAL / RESEARCH / DEPRECATED / REVIEW_REQUIRED。
> 权威等级：A=代码证据 / B=文档已确认 / C=架构已写未实现 / D=Demo 部分 / E=设计目标 / F=待 HW 验证。
> 上一级：`STATUS.md`。

## EgoMotion 伞仓（本仓）

| 路径 | 用途 | 状态 | 权威 | 版本 | 需更新 | 历史 | 可删 | 冲突 |
|---|---|---|---|---|---|---|---|---|
| `README.md` | 伞仓入口 | CURRENT | B | 2026-08-19 | 否 | 否 | 否 | — |
| `docs/STATUS.md` | Source of Truth | CURRENT | A+B | 2026-08-19 | 否 | 否 | 否 | — |
| `docs/DOC_MATRIX.md` | 本文件 | CURRENT | B | 2026-08-19 | 否 | 否 | 否 | — |
| `docs/ADR-001-repository-topology.md` | 仓库拓扑冻结 | CURRENT(FROZEN) | B | 2026-08-17 | 否 | 否 | 否 | 权威副本在 EgoGlove |
| `docs/ADR-002-sensor-bus-topology.md` | 传感器总线拓扑 | PROPOSED | C+F | 2026-08-18 | 否(待 HW) | 否 | 否 | 权威副本在 EgoGlove |
| `hardware/` `software/` `research/` `datasets/` `tools/` `third-party/` README | 占位 | CURRENT(占位) | B | 2026-08-19 | 按需 | 否 | 否 | — |

> Demo1 固件的正式位置在 **EgoGlove 实现仓** (`EgoGlove/firmware/pro/`)，本仓已移除 `firmware/pro/` 占位（ADR-001 YAGNI）。

## EgoGlove 实现仓

| 路径 | 用途 | 状态 | 权威 | 需更新 | 冲突/备注 |
|---|---|---|---|---|---|
| `README.md` | 实现仓入口 | REVIEW_REQUIRED | B | **是** | 引用 `docs/BP/EchoGlove_BP_V2.1.md`（不存在）；`docs/{V7,BP}/` 表述陈旧；缺 V8/Demo1/Phase1A |
| `CLAUDE.md` | Claude 项目指南 | REVIEW_REQUIRED | B | **是** | 唯一真相源列 `docs/BP/`（不存在）；未提 firmware/pro、Demo1、Phase1A、ADR-002 |
| `AGENTS.md` | Codex 项目指南 | REVIEW_REQUIRED | B | **是** | 同 CLAUDE.md；且未提交(untracked) |
| `firmware/shared/hkvt_m3a.{h,c}` | HKVT driver | CURRENT | A | 否 | Phase 1A ✅ (f29f398) |
| `firmware/shared/test/test_hkvt_m3a.c` | HKVT 单测 | CURRENT | A | 否 | 16 项 PASS |
| `firmware/shared/hand_token.{h,c}` | Hand Token v2 | CURRENT | A | 否 | 88 项 PASS |
| `firmware/lite/lib/LSM6DSV16X/` | Lite IMU driver | CURRENT | A | 否 | M2 已验证 |
| `firmware/lite/lib/{Madgwick,LiteSensorManager}/` | Lite 融合 | CURRENT | A | 否 | M2 |
| `firmware/pro/` | Demo1 Phase 1B native ESP-IDF 工程 | CURRENT | A+B | 2026-08-20 | 硬件验证待更新 | 否 | 否 | build OK；raw/seq/ts/quality 落地；200Hz HAODR code-level，**NOT HW-verified** |
| `docs/V7/STRATEGY.md` | 战略冻结 D1-D12 | CURRENT(FROZEN) | B | 否 | V7 权威战略 |
| `docs/V7/ARCHITECTURE.md` | 系统架构+真实性总表 | CURRENT | B | 否 | §8 真实性总表 |
| `docs/V7/README.md` | V7 设计索引 | CURRENT | B | 否 | — |
| `docs/V7/01-07_*.md` | V7 设计文档 | CURRENT | B | 否 | — |
| `docs/V8/00_HUMAN_MOTION_INFRASTRUCTURE.md` | V8 总览 | PROPOSED | C | 否(顶部已标 proposal) | 顶部明确"Architecture proposal only" ✅ |
| `docs/V8/01-04_*.md` | V8 四模型 | PROPOSED | C | 否 | — |
| `docs/V8/05_ARCHITECTURE_FREEZE_REVIEW.md` | V8 freeze review | REVIEW_REQUIRED | B | **是** | 基线 commit 写 `1a162f6`，实际 HEAD `f29f398`；标陈旧 |
| `docs/V8/06_SEMANTIC_FIXTURES.md` | V8 semantic fixtures | PROPOSED | C | 否 | — |
| `docs/migrations/*.md` | 迁移记录 | HISTORICAL | B | 否 | CBM/OpenXR/human-motion 提案记录 |
| `docs/superpowers/plans/*.md` | 历史 plan | HISTORICAL | B | 否 | 已完成 plan 存档 |
| `docs/superpowers/specs/2026-08-17-egomotion-architecture-upgrade-design.md` | 架构升级 spec | CURRENT | B | 否 | HKVT opcode 已修 |
| `docs/superpowers/specs/adr/ADR-001*.md` | 仓库拓扑 ADR | CURRENT(FROZEN) | B | 否 | 权威副本 |
| `docs/superpowers/specs/adr/ADR-002*.md` | 传感器总线 ADR | PROPOSED | C+F | 否(待 HW) | 权威副本 |
| `docs/ARCHITECTURE_MEMORY.md` | 架构记忆 | REVIEW_REQUIRED | B | **是** | 需核对是否陈旧 |
| `docs/datasheet/*.md` | datasheet | CURRENT | B | 否 | esp32s3/p4, lsm6dsv16x |
| `graphify-out/` | Graphify 历史生成物 | HISTORICAL | — | 否 | 已退役，CBM 替代；非默认智能层 |
| `relay/*.py` | relay 代码 | CURRENT | A | 否 | Hand Token codec + OpenXR |
| `.claude/skills/deepresearch-distill/SKILL.md` | skill | CURRENT | B | 否 | — |

## third-party-deepresearch 仓

| 路径 | 用途 | 状态 | 需更新 | 备注 |
|---|---|---|---|---|
| `README.md` | 资料集入口 | CURRENT | 轻微 | 结构说明 OK；research/ 描述写"9 主题"实际 10 |
| `research/index.md` | 全景索引 | REVIEW_REQUIRED | **是** | 列 9 主题，实际 10（含 10_dex_mocap_teleop_tactile） |
| `research/01-10_*.md` | 原理文档 | RESEARCH | 否 | 默认不重写 |
| `paper/*.md` | 论文笔记 | RESEARCH | 否 | — |
| `advicebyAI/*.md` | 头脑风暴 | RESEARCH | 否 | untracked |
| `repo/` | 第三方源码 | RESEARCH(gitignored) | 否 | — |

## BP 资产（独立 **private** 仓 [`PaxonHuang/BP`](https://github.com/PaxonHuang/BP)，唯一 BP 资产仓；产品仓不保留 BP 文件）

| 路径（BP 仓内） | 用途 | 状态 | 备注 |
|---|---|---|---|
| `docs/business/2026-08-18-EgoMotion-Investor-Customer-BP-V1.{md,docx}` | 投资方/甲方 BP V1（当前活跃） | CURRENT | 2026-08-19 自 EgoGlove `docs/business/` 字节级迁移（commit `ff6414d`）；EgoGlove 侧副本已删 |
| `archive/EchoGlove_BP_V2.{docx,md}` / `EchoGlove_BP_V2.1.{docx,md}` | 早期 BP V2 / V2.1（2026-08-19 根目录 V2.1 归档至此） | HISTORICAL | 已从 root / EgoGlove worktree 归位至 BP 仓 `archive/` |
| `archive/{figures,research_1-5,gen_*,h5,plan-v2.1-upgrade}` | 图表 / 研究底稿 / 生成脚本 / 展示 / 计划 | HISTORICAL | 2026-08-14 自产品仓 `docs/BP` 迁入 |

---

## 需更新文档清单（本轮执行）

1. `EgoGlove/README.md` — 修 `docs/BP/` 失效引用；补 V8/Demo1/Phase1A/firmware-pro；标历史
2. `EgoGlove/CLAUDE.md` — 唯一真相源列移除 `docs/BP/`；补 Demo1/Phase1A/ADR-002/firmware-pro
3. `EgoGlove/AGENTS.md` — 同 CLAUDE.md；并 git add（当前 untracked）
4. `EgoGlove/docs/V8/05_ARCHITECTURE_FREEZE_REVIEW.md` — 顶部标 baseline 陈旧（实际 f29f398）
5. `EgoGlove/docs/ARCHITECTURE_MEMORY.md` — 审阅是否陈旧
6. `third-party-deepresearch/research/index.md` — 9→10 主题修正

## 冲突项

- `docs/BP/` 被多处引用但主仓不存在 → 修引用（本轮）
- V8/05 baseline `1a162f6` vs 实际 `f29f398` → 标陈旧（本轮）
- 无其他文档互相矛盾
