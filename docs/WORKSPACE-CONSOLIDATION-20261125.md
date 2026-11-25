# 工作区整合 · 2026-11-25

状态：方案 B 已验收。范围为 Data-First 重构前的工作区治理。先落实当前入口和历史隔离，再考虑释放磁盘空间。

## 只读盘点

27 个入口递归枚举 426,724 个普通文件、34,161 个目录，记录顶层分组、逻辑大小、嵌套 Git 标记、清单和会话索引。扫描跳过 Git 对象目录、不跟随软链、跳过卷的 `lost+found`。归档包仅检查选中的实例，原始视频和所有跨盘副本的逐文件 SHA 比较留到执行阶段。盘点 JSON 和 SHA 位于 `_review_packages/workspace-inventory-20261125/`。容量为扫描时点的近似磁盘占用。

| 来源 | 当前职责与建议 |
|---|---|
| `EgoGlove/` · 3.7 GiB，含 worktrees | 保持实现仓路径。主 checkout 有 `.mcp.json` 和 `.vscode/` 改动，独立保全。只把 Data-First 工作树作为当前实现入口。 |
| `EgoMotion/` 与 `EgoMotion-data-first-architecture-20261124/` | 前者为治理仓，后者为同一仓的研究工作树。治理合同和 ADR 的候选继续放在治理研究分支。若选 B，两仓 Data-First 工作树统一移到同一个 `worktrees/data-first/` 下。 |
| EgoGlove 历史 linked worktrees | `demo2a-camera-mockup` 普通 Git 状态干净，但 1.1 GiB 内含忽略的真实录制、固件日志和 build；先迁移证据。已归档 `demo2a-readiness-closure` 保有 `.vscode/`。`demo2b-design-probe` 有 HANDOFF 改动、未跟踪的 trial21 项目文件及嵌套 CAD 历史，整棵作为冻结恢复路径。 |
| `research-probes/` · 8.3 GiB | 三个大项是 Demo2A 全备份 2.5 GiB、Demo2B retarget 2.4 GiB、开源选型快照 1.7 GiB。逐项查看备份、实采、派生和可重建依赖。旧四板候选、FAIL 与恢复入口归档后以旧路径映射索引。 |
| `_handoff_packages/` · 32 KiB、`_review_packages/` · 1.4 GiB 起 | 交付包与解包工作副本分开。保留一份 canonical ZIP、可再解包说明及已修改的派生证据。两处 Data-First ZIP SHA 已一致（`8d3de7c0…ef239a`）。最新相机原流和 Data-First 冻结包保留可直达。 |
| `datasheet/` · 249 MiB | 供应商原件库，Git 存在两个 tracked 删除和新文件。两个大小写不同的 SDK 子树有 132 个同相对路径文件，全部 SHA 相同。旧目录还含供应商原 ZIP、SDK 内多一份 PDF。保留 `RERVision/` 为候选 canonical 路径，先对照包与 PDF、历史引用和标定 SHA。 |
| `cleanroom/` · 598 MiB | `wiresens-materials` 独立仓及厂商原件为后续硬件工作参考。其他 PCBclean / SPI 实验按冻结版归档。 |
| `third-party-deepresearch/` · 4.0 GiB | 参考仓保留为独立边界。实际有 25 个嵌套上游 clone，包括 DexUMI、FlexiTac、osmo_tactile_glove、reskin_sensor、anyskin、eFlesh 和标定依赖。按 repo、commit、许可和本地补丁索引，核对另一侧 clone 后再收敛。 |
| `reports/`、`screenshots/` | 工程报告及历史图像。依据来源链接汇入负责仓的 docs 或历史归档，保留原件与衍生关系。 |
| `/home/paxon/文档/EgoMotionTemp` · 105 MiB | 草稿、对话、手写标定、早期交付、现场照片混存。唯一原件归档，已入仓内容及重复 ZIP 逐项核重。 |
| `/home/paxon/konnect-r4-probe-20261104` · 28 KiB、`/home/paxon/EgoGloveArchives` · 402 MiB | 前者四个原生工程文件，后者含 rejected layout、closeout、dirty 快照及 red-team 原包。合入历史归档目录树，保留相对路径、Git/EDA 结构、状态与 SHA。 |
| TOSHIBA128G · 75 GiB、WD_DATA · 117 GiB | 前者实采、便携回放与历史标定；后者冷归档（66 GiB 标定、52 GiB workspace transfer，均为约数）。SSD 上有指向 WD 的工作区转移链接，另有四条标定链接；WD 归档内一条链接目前指向未挂载的 546A-0A101 卷。检查每个 link 的目标、挂载身份及会话 manifest 后再迁移。 |
| `.retired/`、`.governance-recovery/`、`.claude-archive/`、`.codex/skills.imported-archive/` | 历史恢复、Agent 旧指令和旧技能。物理归档后从活跃入口和默认索引范围移出。当前 `.agents/`、有效本地配置及独立 BP 仓保留各自边界。 |

盘点另证实 Demo2A 全备份和 N16R8 套件中的 tracked-source 压缩包及固件构建归档 SHA 一致。它们属于可独立验证的套件，是否去重取决于套件重建和消费者引用。继续使用旧四板冻结清单核验 native 资产及失败证据。

## 选项

| 选项 | 工作区变化 | 验收 |
|---|---|---|
| A · 入口清理 | 维持现有物理目录。更新唯一入口、历史索引和 Agent 范围，只移除已确认可再生的无引用缓存和已核验的散装副本。 | 两仓活动入口可达，归档目录退出默认检索，证据及软件入口通过检查。 |
| B · 集中整合（推荐） | A 加统一活动 worktrees、证据/交付功能目录、WD 冷归档。原仓和稳定 SDK 路径保留。移走已核验的历史大目录，清理重建验证通过的副本和缓存。 | 每批路径迁移、Git 状态、哈希和恢复实测。产出实际释放空间及逐项盘点。 |
| C · 深度回收 | B 加外盘全量内容核重、便携包与原流依赖审查、封存冷 worktree，验证后去重。 | 同一证据有完整恢复路径，隔离重放和恢复测试通过。数据扫描及验证时间最长。 |

## B 的目标结构和执行批次

- 本机 `EgoGlove/`、`EgoMotion/` 是独立 Git 根。拟用 `worktrees/data-first/{EgoGlove,EgoMotion}/` 放活动 checkout。只从实现 HANDOFF 和治理 STATUS 进入新工作。
- 本机 `datasheet/` 放供应商 SDK、标定、原件，`third-party-deepresearch/` 放上游参考及主题研究。WiReSens cleanroom 保留其工作边界。
- `evidence/<project>/<session>/` 放现用台架原流、manifest、采集与派生元数据。外盘原流沿既有卷路径保存，由证据索引以卷和相对路径定位。`packages/{handoff,review}/` 放不可变交付及审阅包。
- WD 下拟用 `EgoMotionArchive/<project>/<date>-<purpose>/` 放关闭实验、恢复快照及报告。现有外盘归档先在索引中登记，待软链和消费者验证后再调整。Agent 默认检索只覆盖当前 checkout 及其明确引用，按需访问归档。CBM 索引以物理新路径重验，历史 Graphify 生成物留档。

1. 建路径台账。记录来源、目标、角色、Git refs、ignored/dirty、依赖引用、SHA、恢复方式。提交两仓入口与路径清单。对已有 manifest 只添加迁移台账，不修改封存源文件。
2. 移活动 checkout 与历史证据。Linked worktree 用 `git worktree move`，移动前后核 refs、dirty/untracked、Git 关联及绝对路径消费者。历史块跨盘先复制，核逐文件 SHA、软链和 manifest，再做恢复演练。清理历史目录的入口文档提交一批。
3. 去重与清空候选。至少保留 canonical 证据及完整恢复链。真实失败原流、CAD 候选、未提交内容及独立套件的唯一成员归档。删除候选限于已核重且没有独立包依赖的副本、已验证重建的产物和无用途缓存。完成后独立提交状态、索引及空间回收记录。

Git 操作依据 [git-worktree 官方手册](https://git-scm.com/docs/git-worktree)。

## B 执行验收

甲方选择 B。两个 Data-First checkout 位于 `worktrees/data-first/{EgoGlove,EgoMotion}`。根 checkout 分别留在 `EgoGlove/` 与 `EgoMotion/`。以活动 worktree 中的 HANDOFF 与 STATUS 为主入口。

| 位置 | 日常用途 |
|---|---|
| `worktrees/data-first/` | 活动实现、评估与治理。 |
| `evidence/data-first/`、`evidence/workspace/` | 当前采集、冻结 SHA、恢复证据与迁移台账。 |
| `packages/handoff/`、`packages/review/` | 原始交付包、审阅件与历史入口。Data-First ZIP canonical 位于 handoff，review 路径链接到它。 |
| `datasheet/RERVision/`、`cleanroom/wiresens-materials/`、`third-party-deepresearch/` | 供应商 SDK 与原标定、WiReSens 独立材料及上游参考。 |
| WD 下 `EgoGloveDemo2A-archive/EgoMotionArchive/` | 旧工作树、试验、评审件、临时研究资料。卷根由 root 所有，使用既有可写外盘归档父目录。 |
| TOSHIBA128G 与 WD 既有数据目录 | 历史原始录制与便携回放。现存跨卷链接依原卷可用性解析，`546A-0A101` 仍待挂载复核。 |

迁移审计位于 `evidence/workspace/20261125-consolidation/`。其中 `archive-map.tsv`、`historical-worktrees.tsv` 和 `cutover.tsv` 提供原路径、目标和实际切换记录。兼容软链用于回查历史清单及运行历史入口。日常检索以活动 worktree 为范围。

历史 worktree 在 WD 上保留原分支、HEAD、dirty/untracked 与嵌套 Git 文件，Git 已登记真实路径并标记 removable-volume lock。挂载 WD 后，使用 `git -C EgoGlove worktree list` 定位历史 checkout。需要迁回时，先核对表中 SHA，再移动已验证的快照并用 `git worktree repair` 修复登记路径与 Git 指针。旧四板仍为 PAUSED_RESEARCH / NOT_RELEASED。

校验覆盖 39 组迁移、145,850 个文件项。切换后按旧路径复验四板冻结清单 67,119 项和云审阅清单 84 项。工作区卷可用空间净增 13.44 GiB，取录制新 episode 前读数。伞仓根目录的 AGENTS、CLAUDE 和检索范围配置列入本地哈希台账。

## EgoGlove 根 checkout 按用途整理

GitHub 仓库 `PaxonHuang/EgoGlove` 的默认分支已从 `docs/demo2a-readiness-closure` 切为稳定分支 `main`，本地 `origin/HEAD` 已同步。活动实现继续从 `worktrees/data-first/EgoGlove` 进入。合入前审阅 `main` 与 Data-First 的分叉，以及根 checkout 上待核对的 `12026b9`、`2ab8fb4`。

WD 卷的 `EgoGloveDemo2A-archive/EgoMotionArchive/workspace/20261125/EgoGlove-root/` 按用途保存 Demo1 原始串流与日志、MuJoCo 模型诊断、历史 Graphify 快照和本机编辑器设置。55 个文件经 SHA-256 校验。`RESTORE.json` 将归档相对路径映射回伞仓相对路径。恢复前在归档根执行 `sha256sum -c SHA256SUMS.txt`。

根 checkout 清除了 PlatformIO 与 ESP-IDF 的构建输出、主机测试二进制、pytest 缓存和一个零字节录制，共 178,884,733 字节。跟踪源码、Demo1 golden fixture、`sdkconfig` 和本地禁用 MCP 服务的 `.mcp.json` 保留。
