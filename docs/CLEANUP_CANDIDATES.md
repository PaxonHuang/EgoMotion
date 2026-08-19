# Cleanup Candidate List (2026-08-19)

> **本清单不执行任何删除。** 所有不可逆操作（rm/git rm/worktree remove）需用户逐项确认后才执行。
> 分类：KEEP / UPDATE / ARCHIVE / REVIEW_REQUIRED / DELETE_CANDIDATE。
> "旧" ≠ "冗余"。历史/竞赛/研究资料默认 KEEP 或 ARCHIVE。

---

## A. KEEP（明确保留）

| 项 | 位置 | 理由 |
|---|---|---|
| V7 全部文档 | `EgoGlove/docs/V7/` | 战略冻结 D1-D12 权威 |
| V8 全部文档 | `EgoGlove/docs/V8/` | proposal，明确标注状态后保留历史价值 |
| ADR-001/002 | `EgoGlove/docs/superpowers/specs/adr/` + EgoMotion `docs/` | 冻结决策 |
| HKVT-M3A driver + 单测 | `EgoGlove/firmware/shared/hkvt_m3a.*` + `test/` | Phase 1A ✅ |
| Hand Token v2 + 单测 | `EgoGlove/firmware/shared/hand_token.*` + `test/` | ✅ |
| Lite driver + 单测 | `EgoGlove/firmware/lite/lib/` + `test/*.c` | M2 已验证 |
| relay 代码 | `EgoGlove/relay/*.py` | ✅ |
| research/ 10 主题 | `third-party-deepresearch/research/` | RESEARCH，默认不重写 |
| paper/ | `third-party-deepresearch/paper/` | RESEARCH |
| migrations 记录 | `EgoGlove/docs/migrations/` | HISTORICAL，保留 |
| superpowers/plans 历史 | `EgoGlove/docs/superpowers/plans/` | HISTORICAL，保留 |
| BP V1 + 历史 BP | `PaxonHuang/BP`（**private**，唯一 BP 资产仓） | CURRENT（`docs/business/` BP-V1）+ HISTORICAL（`archive/` V2/V2.1） |

## B. UPDATE（本轮已执行）

| 项 | 改动 |
|---|---|
| EgoGlove README.md | 修 docs/BP/失效引用 → 指向独立 BP 仓 `PaxonHuang/BP`；补 V8/Demo1/Phase1A |
| EgoGlove CLAUDE.md | 唯一真相源移除 docs/BP；补 V8/ADR/跨仓真相源/Demo1/Phase1A |
| EgoGlove AGENTS.md | 同 CLAUDE.md；并 git add（原 untracked） |
| EgoGlove docs/ARCHITECTURE_MEMORY.md | 3 处 docs/BP 引用 → V8/ADR；补 Demo1 Phase 1A 段 |
| EgoGlove docs/V8/05 | 顶部标 baseline 陈旧（实际 f29f398），V8 仍 proposal |
| third-party-deepresearch README.md | "9 主题" → "10 主题" |
| third-party-deepresearch research/index.md | 陈旧 spec 引用 → 当前代码+V7 |

## C. ARCHIVE（历史保留，不作当前真相）

| 项 | 位置 | 建议 | 需用户确认 |
|---|---|---|---|
| 早期 BP V2/V2.1 资产 | `EgoGlove/.claude/worktrees/investor-customer-bp/docs/BP/`（untracked） | 保留原地 或 归档到 `EgoGlove/docs/archive/BP-v2.1/` 或 `EgoMotion/docs/archive/` | **是**（归档路径选择 + 是否 git add） |
| EchoGlove 挑战杯历史材料 | 历史 BP/竞赛文档 | HISTORICAL/CONTEST，保留 | 否 |
| graphify-out 历史生成物 | `EgoGlove/graphify-out/`（57 tracked）+ `relay/graphify-out/`（10 tracked） | 已退役（CBM 替代）；保留为历史生成物 | 否（但见 D/E） |

## D. REVIEW_REQUIRED（需用户确认）

| 项 | 问题 |
|---|---|
| BP worktree `.claude/worktrees/investor-customer-bp/` | 是否保留？BP V1 已 merge 主分支并 push；worktree 删除属不可逆 |
| 早期 BP V2.1 资产归档路径 | A 原地 / B EgoGlove docs/archive / C EgoMotion docs/archive |
| `graphify-out/` 已 tracked 的 57+10 文件 | 已退役但被 track；是否 `git rm --cached` 并修 .gitignore？（见 E） |

## E. DELETE_CANDIDATE（高度疑似冗余，须用户确认后删）

| 项 | 位置 | 理由 | 建议 |
|---|---|---|---|
| `firmware/shared/test/test_hand_token` | EgoGlove（**tracked** 二进制，0 字节） | 编译产物误入版本控制；lite/test 同类二进制未被 track | `git rm --cached` + 加 .gitignore |
| `.claude/worktrees/investor-customer-bp/docs/BP/~$hoGlove_BP_V2.1.docx` | worktree（untracked） | MS Office 临时锁文件，无内容 | 删（若仍存在） |
| `.gitignore` 第 56 行 `.graphify-out/` | EgoGlove | **BUG**：应为 `graphify-out/`（无前导点），导致 graphify-out 未被忽略、57 文件被 track | 改为 `graphify-out/`；是否 `git rm --cached -r graphify-out/ relay/graphify-out/` 须用户确认 |

---

## 本轮已执行的不可逆操作

**无。** 所有改动均为新建文件或 Edit 文档内容，无 rm/git rm/worktree remove。

## 待用户审阅的决策点（执行 commit/push 前需回应）

1. **`graphify-out/` 处理**：修 `.gitignore` BUG（`.graphify-out/` → `graphify-out/`）是否同意？是否一并 `git rm --cached -r` 已 tracked 的 57+10 个 graphify-out 文件？（这会把它们从 git 移除但保留磁盘文件，可逆性：文件仍在，但 git 历史会记删除）
2. **`test_hand_token` 二进制**：是否 `git rm --cached firmware/shared/test/test_hand_token` + 加 .gitignore `firmware/*/test/test_*`？
3. **早期 BP V2.1 资产**：归档路径 A/B/C？
4. **BP worktree**：保留还是 remove？
5. **Office 锁文件 `~$`**：同意删（若存在）？

> 若你希望本轮先不处理 1-5 任何删除类操作，仅提交文档治理 + EgoMotion 脚手架，我可直接进入 commit/push（保留 graphify-out/test_hand_token 现状不动）。
