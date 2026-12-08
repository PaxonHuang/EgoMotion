# Data-First 工作区导航与权威来源

从 [EgoGlove HANDOFF](../../EgoGlove/HANDOFF.md) 接当前实现，从 [EgoMotion STATUS](STATUS.md) 看跨仓状态与 ADR。资料的物理路径以本页为入口，实测及版本证据以 [EgoGlove 证据索引](../../EgoGlove/docs/research/index.md) 引用的原件与清单为准。目录路径相对于 `/home/EchoGloveHugeProjects`。 [工作区整合与历史切换记录](WORKSPACE-CONSOLIDATION-20261125.md)

| 位置 | 权威来源与管理方式 |
| --- | --- |
| `worktrees/data-first/EgoGlove/` | 活动实现工作树。任务入口、实现源码、可重复验证工具和证据索引由现有 EgoGlove Git 仓版本化。核软件版本用实际 worktree 的 commit 及工作区状态。 [项目入口](../../EgoGlove/AGENTS.md) |
| `worktrees/data-first/EgoMotion/` | 活动治理工作树。跨仓状态、ADR、语义合同和工作区导航由现有 EgoMotion Git 仓版本化。 [状态](STATUS.md) · [文档矩阵](DOC_MATRIX.md) |
| `worktrees/data-first/` 和伞目录 | 两个工作树的共同父目录，供本地导航。Git 对象分别由 `EgoGlove/.git` 与 `EgoMotion/.git` 托管。用 `git -C <worktree> rev-parse --show-toplevel --path-format=absolute --git-common-dir` 核实路径归属。 [Git worktree 手册](https://git-scm.com/docs/git-worktree) |
| `evidence/data-first/<session>/` | 原始采集、失败记录、CAD 导出与同次派生件的本地证据。仓内索引链接到指定 session，由原流、manifest、校验和及必要时的卷名确认版本。 [证据目录](../../../../evidence/data-first/) · [证据索引](../../EgoGlove/docs/research/index.md) |
| `packages/handoff/`、`packages/review/` | `handoff` 保存收到或交接的包，`review` 保存独立审阅快照和导航。多个入口指向同一原件时以索引声明的 canonical 包和 SHA-256 为准。新修订单独命名，保留旧包和回执。 [交接包](../../../../packages/handoff/) · [审阅包](../../../../packages/review/) |
| `evidence/workspace/`、`evidence/archive/`、`packages/review/archive/` 与外盘历史 | 迁移台账、归档和恢复记录。找旧路径先查 `archive-map.tsv`；外盘工件核卷名和相对路径，兼容软链用 `realpath -e` 定位，卷离线时记为未核。 [迁移表](../../../../evidence/workspace/20261125-consolidation/archive-map.tsv) · [历史 worktree](../../../../evidence/workspace/20261125-consolidation/historical-worktrees.tsv) |
| `datasheet/`、`cleanroom/wiresens-materials/`、`third-party-deepresearch/`、`BP/` | 按任务引用供应商资料、独立 WiReSens 材料、第三方研究或商业资料。各自沿用已有仓库边界。上游资料按厂商、版本、原始来源和许可定位。 |

日常版本控制覆盖两仓的文字、源码与可复用工具。证据目录、交付包及其子目录按原件索引与哈希管理。若某个子项目以后有独立维护人、访问范围和发布周期，再评估单建仓。某次实验脚本沉淀成常规工具时，归入负责仓，证据仍链接到当次输出。

## 按工具进入

- **VS Code** 使用 **File → Open Workspace from File** 打开 [Data-First.code-workspace](../Data-First.code-workspace)。默认搜索覆盖两个活动根，并关闭搜索跟随符号链接。证据与 ZIP 从仓内导航按需打开。此工作区使用两个活动 worktree 的兄弟目录布局。 [VS Code 多根工作区](https://code.visualstudio.com/docs/editing/workspaces/multi-root-workspaces)
- **本地 Codex** 从实际目标 worktree 启动单仓任务。从伞目录启动跨仓任务时，先读根 `AGENTS.md` 与两仓入口，再定点读取外部证据。结构查询选 CBM 工程 `home-EchoGloveHugeProjects-worktrees-data-first-EgoGlove` 或 `home-EchoGloveHugeProjects-worktrees-data-first-EgoMotion`，核返回绝对路径及覆盖。涉及台架日志、CAD 和包时直接读指定文件及对应 SHA；旧根 checkout、历史索引和 Graphify 快照按需查。
- **云端 GPT 或云端 Codex** 按任务提供已获授权的远程仓库版本，或使用现有 `packages/review/` 的指定审阅包。交接写清两仓 commit、审阅问题、入口文件和包哈希。对照包内已有内容和远端实际可见版本。本机路径仅供回查。 [ChatGPT GitHub 访问](https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt) · [Codex 本地与云端环境](https://learn.chatgpt.com/docs/environments/modes)

## 新证据如何进入索引

1. 在对应 session 保留原件，记录 `run_id`、原始来源和位置、校验和，以及相关源码 commit。硬件/EDA 另外记录实物与版本标识、工程／文档 UUID 和源导出哈希，分别标出实测、操作者报告和离线推导。
2. 在 [EgoGlove 证据索引](../../EgoGlove/docs/research/index.md) 加一条可点击入口，指向 session 的 README、manifest 或回执。发生状态变化再更新 `HANDOFF.md` 或 `STATUS.md`，摘要引用同一条证据。
3. 需要交接审阅时冻结一份具名包。把输入清单及输出包 SHA 一起记录，明确对照的源码或设计修订，兼容链接指回原件。跨机缺卷或未获包时，通过 manifest 识别缺件和恢复位置。

历史双区触觉的路径示例见 [候选证据与后续接力](../../EgoGlove/docs/research/index.md#2026-11-30-tactile-node-双区候选)。

## 当前 PCB 工作入口

[ADR-004 16P 首件](../../EgoGlove/docs/hardware/adr004-16p-first-article.md) · [归档与路径映射](../../../../evidence/archive/adr004-before-16p-20261208/README.md)

## 2026-12-03 接力快照与独立夹具

- 12 月 3 日的执行依据见 [当日 ADR-004](ADR-004-demo2b-mvp.md#2026-12-03-下一轮实施决定) 和 [分任务 Prompt](../../../../packages/handoff/adr004-dz-bench-field-guide-20261201/NEXT-SESSION-PROMPT.md) 开始。[现场交互](../../../../packages/handoff/adr004-bench-quick-guide-20261201/index.html) · [详细技术手册](../../../../packages/handoff/adr004-dz-bench-field-guide-20261201/index.html) · [Notion 交接镜像](https://app.notion.com/p/4248c48ddd358177819ce15f3a213764)
- [12-02 主线审阅包](../../../../packages/review/adr004-demo2b-mainline-redteam-20261202/README.md) 是静态快照。[12-03 归档台账](../../../../evidence/archive/adr004-session-20261203/README.md) 定位旧审阅包、旧版 Guide 与临时工作记录。
- [被动夹具 EasyEDA 制造审查包](../../../../packages/review/passive-matrix-fixture-easyeda-v4-rev1.0-20261203.zip) 为独立验证资产。该原生包已有布局、DRC 与 CAM 对账，外部 DFM 和实物验收待取。现用 2×2 面包板按实测断电验收。

## 2026-12-01 审阅包与归档

- 历史红队从 [九项待办](ADR-004-REVIEW-BACKLOG-20261201.md) 和 [审阅包 README](../../../../packages/review/adr004-data-first-redteam-20261201/README.md) 进入。[ZIP](../../../../packages/review/adr004-data-first-redteam-20261201.zip) · [SHA-256](../../../../packages/review/adr004-data-first-redteam-20261201.zip.sha256)
- 11-30 分区方案包、两份作废录制与可重建缓存见 [收尾归档台账](../../../../evidence/archive/adr004-session-20261201/README.md)。原审阅包和旧录制路径保留兼容入口。有效载荷原流继续由原证据索引定位。
