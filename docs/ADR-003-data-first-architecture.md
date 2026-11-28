> 历史候选。当前阶段、四板决策、接口和 SOP 由 [ADR-004](ADR-004-demo2b-mvp.md) 取代。以下原文保留供追溯。

# 2026-11-25 甲方决定与实测

Demo2A 整套硬件接入暂停。P0 先以 AR0234 独立 USB 推进，12 个真实 NV12 回调已通过离线校验。WiReSens 组装贴焊完成，未烧录。Demo2B 暂不考虑全指 IMU 加 PaXini 路线。EMF 和磁编码器均可参与后续有限对照，以技术与成本可控、独立真值、重复性和任务收益决策。四板继续 PAUSED_RESEARCH / NOT_RELEASED。执行入口 `/home/EchoGloveHugeProjects/worktrees/data-first/EgoGlove/HANDOFF.md`。

---

# ADR 候选：Data-First / 旧四板暂停开发

状态：架构合同候选。甲方 2026-11-24 暂停四板的决定已生效。四板 PAUSED_RESEARCH / NOT_RELEASED。实际冻结与当前采集状态见 `/home/EchoGloveHugeProjects/worktrees/data-first/EgoGlove/HANDOFF.md`，证据根为 `/home/EchoGloveHugeProjects/evidence/data-first/data-first-evidence-20261124`。本候选不授予制造或实机执行资格。

## Current Truth

- 2026-11-26 真实 ChArUco 与取放支持候选桌面板坐标系轨迹。保留 `table.charuco` 和相机帧的显式身份，基座及手背安装外参另行实测。运动丢标保留缺失，离线门禁证据与真实执行资格独立。

- 11-23 审阅包 84 项 SHA 校验通过。本包独立复核的该快照 commit 是 `70e553b0df1373461d1db7fc7f2443f6b78283e9`（`evidence/git-commit.txt`）；共享会话提示词中 `fb122433...` 是更早引用，勿据此回退。
- Core 56e：422 未连、430 DRC violations（含22 thermal）、parity 0；159 SMT 位姿，仍有28项料号/字段待确认。未连和 DRC 是不同字段。56e 不具备制造资格。Near v32 仍是原生基线，B3是独立候选，回流OPEN；Far/Wrist直焊，实物与供应商处置未闭合。
- 既有 Demo2A 六路IMU、PaXini官方USB及视觉有历史正式采集证据，当前实物可用性和重连需重新短测；这不是今天已经PASS。11路四板未放行，不能当成可交付成品。
- AR0234 序列 2609090201 的 SDK 实际输出为 3840×1200 NV12。外触发断开时，物理遮挡与三位置 ArUco 初检支持左半幅 K1、右半幅 K2。独立重新标定、IMU 时钟和偏移仍待验证。
- WiReSens 已贴焊组装，固件未烧录，原包采集/离线组帧已存在。未证明真实阵列速度/稳定性；不得将上游配置、理论扫描率或预测值当测量。

## 战略决定

选择 C：冻结复杂11 IMU四板，不把它作为第一代数据产品前置依赖。暂停 trial57、Near B3 优化、全面布线和制造审批；不删除任何历史、失效候选、原生文件或合同。旧功能缺陷是真实 OPEN，不因战略调整变成 PASS。

新主线：利用已到货或历史可运行的独立模块，首先录出真实、有质量标签、可复放、能被机器人消费的 episode；用相同任务的实际效果决定下一代商业 BOM。研发方向不等同于产品配置。长期保留 Soft（IMU/视觉）与 Exo（编码器/视觉）候选，不同时开发两件整手产品。

| 优先级 | 当前决定 | 退出/恢复依据 |
|---|---|---|
| P0 | AR0234 独立 USB、腕部 Marker。Demo2A 整套接入暂缓 | 一次真实可追溯录制与回放 |
| P0 | SO-101 受控桌面重定向、clutch、离线回放、dry-run | 合格PoseSource及机器人安全门禁后才实机 |
| P1 | WiReSens单阵列/关键区 | 真实完整扫描、重复接触/零漂和缺包证据 |
| P1 | 单关节→最多食指/拇指编码器对照 | 独立真值、重复穿戴、任务增益、成本 |
| P1 | 时钟语义与可观测同步事件 | 真实需要和接口书面证据后才启用硬触发 |
| PAUSED | 11 IMU Core、Near B3/Far/Wrist迭代、同轨PCB/SMT | 仅满足SOP重新开工条件后另行批准 |
| DEFERRED | 全手压阻、EMF自研、完整外骨骼、全身动捕、量产PCB、学习式大模型训练 | 有下游任务与可验证优势时独立立项 |

建议四周投入 40% 实采、25% 定位与机器人映射、20% 有界运动学对照、15% 同步与质量；旧四板续布 0%。比例是资源上限方向，不是工期承诺。最先解锁真实 episode，不能把四个方向都变成新的大工程。

## 两份共享会话的整合与纠偏

| 议题 | 采纳内容 | 纠偏/明确边界 |
|---|---|---|
| ChatGPT 止损研究 | 现在停止布线、先真实数采、保留现有硬件、独立数据节点、有限编码器验证、按下游价值选BOM | 不使用旧 commit 作为当前工作树；不把所谓产业主流当市场份额统计或充分验收 |
| Qwen 全身动捕 | 不以全身为SO-101前提；把可观测性、标定、不确定度、provenance、评估器提升为核心；SlimeVR仅作参考 | Qwen问题中的11 IMU/全手触觉/多AR0234“拥有”描述不能覆盖真实状态；软硬件完成度按本地证据 |
| SO-101 | 腕/手掌位姿、开合、IK、安全、机器人反馈 | 六个舵机中一个是夹爪，机械臂是5关节。任意6DoF位姿不保证可达，使用目标投影/受约束IK。不得按6DoF机械臂设计 |
| 全身 | 未来上肢/躯干可选输入，不丢失扩展性 | 无需为首个任务加入Body Solver或多IMU全身网络。SlimeVR输出不能未经独立验证当度量级训练真值 |
| Solver | 协议统一、可替换算法；分解感知、重定向、本体差异不确定度；独立Evaluator；保留来源/版本/哈希 | 不强制Grasp→Hand→Body→Task串行：不同任务可选依赖。平行夹爪先用几何映射和约束IK；latent模块暂作为离线研究，非实时执行前置 |
| Contact | 接触区、接触/释放、可追溯布局与标定 | 原始压阻值不等于牛顿，不提供完整剪切力、接触法向或摩擦系数。无可信参数不宣称力闭合或三维力 |
| 产品分层 | Ego视频、手部运动学、接触增强三类交付能力 | fidelity_tier仅作为可选质量标签，依据证据，不因设备类型自动授予A/B级；先复用schema现有quality字段 |
| 同步 | 独立时钟、事件映射、独立Sync Node候选 | 同脉冲≠同曝光≠同ADC采样。统一触发不是首录门禁；R18 DNP，旧同步线断开 |

## 模块化逻辑架构

Vision(Ego/EXO/Wrist) + Kinematic(IMU/Encoder/CV/EMF) + Tactile(PaXini/WiReSens) → 独立USB/设备API → Capture Runtime → Raw+Clock+Calibration+Quality → Canonical Interaction/PoseSample → 可选Retarget适配器 → Feasibility/Safety → Robot Execution/Evaluator → LeRobot/训练导出。

Sync Node 单独管理经验证的参考边沿和时间关系，不搬运所有设备数据。当前仅复用裸ESP32-S3台架和已有逻辑参考；不创建新PCB。

治理归属：EgoMotion保存ADR与架构合同；EgoGlove保存实现、测试、证据索引。若本地仓库/路径不存在，只记录候选ADR及下一步，不新建重复工程。

## 首阶段接口合同

沿用现有 Demo1Frame v1、canonical-20/FK21、Hand Token v2、egomotion.observation@0.1.0、PoseSample 和缺失语义。GLOBAL_WRIST 继续拒绝。记录原包、原始 tick/序号/epoch、主机单调接收时刻、校准与质量。未知字段保留缺失。实采、离线回放、派生、合成及实机执行各自追溯。

固定相机经 T_base_camera × T_camera_marker × T_marker_hand 生成基座位姿。五轴臂 IK 优先位置、软约束姿态，独立夹爪；求解与安全门禁分离。记录本体、模型哈希、残差、限位与拒绝原因。无合格定位或实机资格保持 HOLD/FAULT，实机任务结果只由真实反馈核定。重新立项按 SOP 的重复任务收益、有效小时成本、明确下游、预算与甲方另行批准执行。
