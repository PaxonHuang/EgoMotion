# EgoMotion 协作指南

- 当前研发先读 Data-First 分支的 `docs/STATUS.md` 和 `docs/WORKSPACE-INDEX.md`，再进入 EgoGlove 对应 worktree 的 `HANDOFF.md` 核对实现、证据和停点。工作区位置核对本机 `MAINLINE.md`。
- 本仓维护跨仓状态、ADR 和数据契约。实现变更进 EgoGlove，商业资料进独立私有 BP 仓。更新状态时引用对应批次的验收范围与证据，历史与提案保留原日期和标签。
- 采集原件、冻结证据及归档按活动分支的 `docs/WORKSPACE-STORAGE.md` 追溯。保持已有 worktree 修改，避免提交本机大文件和敏感资料。
- Linear 维护任务状态、负责人及阻塞，Notion 维护手册与阶段纪要。同一验收结论引用同一个 issue 和证据版本。
- 结构查询按工作区约定使用 Codebase Memory。修改后刷新相关索引；Graphify 仅按明确授权重建。
- 提交身份为 `PaxonHuang <quenchkidney@outlook.com>`，提交前运行 `git diff --check`。推送须获授权，禁止 force-push。
