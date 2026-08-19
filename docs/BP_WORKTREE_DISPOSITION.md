# BP Worktree Disposition Plan (2026-08-19)

> ⚠️ **已执行完毕（2026-08-19）**：本方案的全部决策均已落地 — worktree `investor-customer-bp` 与分支已删除；BP V1 已字节级迁移至独立 **private** 仓 [`PaxonHuang/BP`](https://github.com/PaxonHuang/BP) `docs/business/`（唯一真相源）；早期 V2/V2.1、figures、research、gen 脚本、h5 已归档至该仓 `archive/`，且根目录 V2.1 + `.plan.md` 亦于同日归入 `archive/`。EgoGlove 侧不再保留任何 BP 文件。以下为历史调查记录，仅作 provenance。

> 不可逆删除前需用户审阅。本文件只记录方案，不执行删除。

## 调查结论

`EgoGlove/.claude/worktrees/investor-customer-bp/` 是 EgoGlove 的 git worktree（`git-dir: EgoGlove/.git/worktrees/investor-customer-bp`），分支 `worktree-investor-customer-bp`，状态 locked。

### 1. BP V1（最新/权威）— 已归位，无需迁移

- 文件：`docs/business/2026-08-18-EgoMotion-Investor-Customer-BP-V1.{md,docx}`
- commit `543d678` + `c7f1006` **已在 `feature/human-motion-infrastructure` 分支历史**（且已 push 到 origin）。
- worktree 分支与主分支无 divergence（`git log feature..worktree` 为空）。
- **结论：BP V1 已在主分支 `docs/business/`，归位完成。无需任何迁移动作。**

### 2. 早期 BP V2/V2.1 资产 — untracked 本地副本

位于 worktree 工作树 `docs/BP/`，**不被任何 git commit/branch 跟踪，也不被 .gitignore 覆盖**（`git status --ignored` 不显示）。它们是纯本地未追踪文件：
- `EchoGlove_BP_V2.1.{md,docx}`、`EchoGlove_BP_V2.{md,docx}`、`README.txt`
- `figures/*.png`（8 张）
- `research_1..5_*.md`（5 份）
- `gen_docx.py`、`gen_figures.py`、`h5/index.html`
- `~$hoGlove_BP_V2.1.docx`（MS Office 临时锁文件）

**背景**：commit `5c49638` "move docs/BP to shared top-level BP/" 把这些从主分支删除，但目标 `BP/` 从未创建——资产从 git 历史中遗失。唯一存活副本就是 worktree 磁盘上的这些 untracked 文件。

### 3. 处置方案（交用户审阅，不自行删除）

| 资产 | 建议处置 | 理由 |
|---|---|---|
| `EchoGlove_BP_V2.1.{md,docx}` + figures + research_1-5 + gen 脚本 + h5 | **ARCHIVE**：保留在 worktree 原地（HISTORICAL），或经用户确认后 `git add` 到一个明确的 archive 路径（如 EgoGlove `docs/archive/BP-v2.1/` 或 EgoMotion `docs/archive/`）以可追踪方式保留 provenance | 早期竞赛 BP，有历史价值；不应散落为 untracked 易丢 |
| `~$hoGlove_BP_V2.1.docx` | **DELETE_CANDIDATE** | MS Office 临时锁文件，无内容价值 |
| worktree 本身（`.claude/worktrees/investor-customer-bp/`） | **REVIEW_REQUIRED**：是否保留该 worktree | 它已完成使命（BP V1 已 merge 到主分支并 push）；但 worktree 删除属不可逆操作，需用户决定 |

### 4. 本轮不执行的动作

- 不删除 worktree。
- 不删除任何 BP 文件。
- 不 `git add` 早期 V2.1 资产（先等用户决定归档路径）。
- 不删除 Office 临时锁文件（列入 DELETE_CANDIDATE 等审）。

## 给用户的决策点

1. 早期 BP V2.1 资产归档到哪？（A 保留 worktree 原地不动 / B git add 到 EgoGlove `docs/archive/BP-v2.1/` / C git add 到 EgoMotion `docs/archive/` / D 其他）
2. `~$hoGlove_BP_V2.1.docx` Office 锁文件是否同意删除？
3. BP worktree 是否保留？（保留则不动；若删则需 `git worktree remove`，属不可逆）
