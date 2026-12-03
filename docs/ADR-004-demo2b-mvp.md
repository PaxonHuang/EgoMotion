# ADR-004 · Demo2B MVP 与接口边界

状态：甲方决定已生效（2026-11-24 战略纠偏，2026-11-26 落地）。[共享讨论](https://chatgpt.com/share/6b071bf1-60bc-83e9-ba6f-f6881b5f7dc3)。本 ADR 与下方 SOP 取代 ADR-003 的阶段优先级、旧四板恢复条款和 11-24 交接包 SOP。历史证据按原版本保留。

## 2026-12-03 下一轮实施决定

- **T0**。AR0234 双目／SDK IMU＋原版 FlexiTac V2 另录新批次。12-02 冻结降级回放继续留档，原联合录制与回放 PASS、8 ADC A/B FAIL、同步限制及缺失保留。
- **VIO**。Kalibr 离线标定，OpenVINS 在 Ubuntu x86_64 回放稀疏特征双目＋相机 IMU 的 MSCKF 局部 VIO。独立验证标定、时基及丢跟踪；现为 BLOCKED。
- **AFE-Lite**。首版手背单区 3×4 直接进入嘉立创 EDA Pro V4 PCB/PCBA。2×2 面包板只做断电核线和被动负载。旧四层 Rev A 冻结为桌面参考。实物验收、制造放行及下单按既有门禁。
- **FPC／WiReSens**。圆角 12 × 11 mm 8P 样片采用 FH34SRJ-8S-0.5SH(50)，单面金手指朝下，164 mm 为右食指实座纸样导出的首样候选总尾长。30P 直插退出活动路线。新 WiReSens 裸板由甲方手焊，旧板原状，按相同 BOM、固件、手型 FPC 和刺激重测；0x2F 有界诊断。
- **交付**。两台 Demo2B EVT 优先交期，五项任务各自开会话。旧 Core 四板 REJECTED / NOT_RELEASED，SO-101 离线，外触发断开。

[活动交接与实测值](../../EgoGlove/HANDOFF.md) · [分任务 Prompt](../../../../packages/handoff/adr004-dz-bench-field-guide-20261201/NEXT-SESSION-PROMPT.md)

## 2026-12-02 晚间实施决定

以下为当晚决定快照。

- 首演接受 60.012 s AR0234 双眼／SDK IMU＋原版 FlexiTac V2 的降级 T0 真机回放。联合录制与回放 PASS，预登记 8 ADC 的 A/B 仍 FAIL，VIO 独立验证且目前 BLOCKED。保留 3.19% 触觉未确认边界字节、1.503 s 最长相机接收间隔及逐源时间语义。正式 MVP 退出条件沿用下表。
- 203 位号四层 Rev A 冻结为桌面参考，制造 HOLD。暂停大规模优化，局部 DFM 修复和实际报价经济时再报批小批。现阶段复用 AFE-Lite 单／多 TIA 台架对照，按实测选择拓扑。
- 批准新 WiReSens 裸板同版人工装配对照，保持旧板原状。用对应的 PCB/BOM/CPL、相同官方固件、FPC 和刺激；现阶段采用手焊。原版 J3 0x2F 每个有条件的对照启动有界取证，持续有效扫描后再接 FPC。刷写、制造与下单按原门禁。
- 面包板是当前独立 2×2 无源夹具。新装配的 R0/R2/C0/C1、六对空载隔离和原报 R2C2 的真实端点须实测。ADP-1128 裸板已报导通及隔离通过，装座实配待验，留作 16P 旧接口诊断。
- 新 8P 优先一款圆角 3×4 样片，以 1:1 实印、拇食抓捏和实际座尾证据定尺寸。30P 异形留作参考。

[晚间一页回执](../../../../evidence/data-first/adr004-evening-20261202/RECAP.md) · [现场操作](../../../../packages/handoff/adr004-bench-quick-guide-20261201/index.html) · [技术手册](../../../../packages/handoff/adr004-dz-bench-field-guide-20261201/index.html)

## 阶段与验收

| 阶段 | 交付边界 | 退出证据 |
|---|---|---|
| Demo2B MVP | Ubuntu 上以原版 WiReSens 16×16、FlexiTac V2 16×32 和 Rervision 双 AR0234＋相机 IMU 跑通采集。新 PCB/FPC 可独立研发。PaXini 为历史 Demo2A 基线 | 两套触觉各自短录和最小 A/B，至少一个真实联合 episode 可离线重放与复核接触事件，交付源清单、缺失、时间资格和布置 |
| Demo2B | 自研 Tactile-Node，SO-101 示教、数据集与训练闭环 | Tactile-Node 相对原版有实测收益，示教和反馈可追溯，导出数据通过校验，固定任务完成训练及留出评估 |
| Demo2C | 磁编码器单指、运动学与接触融合，再评估多指外骨骼 | 独立角度参考、重复穿戴、任务消融通过后扩指。比较视觉，视觉＋触觉，视觉＋触觉＋单指编码器。报告效果、维护耗时及单位有效片段成本 |
| Demo3 | 跨本体重定向，LeRobot 与 VLA 适配 | 同一交互意图在至少两种本体上有可复验映射、拒绝行为和任务评估 |

旧 11 IMU-Core 四板归档状态为 **REJECTED / NOT_RELEASED**。停止 Core 续布、trial 搜索、制造放行及旧 SOP 恢复流程。后续新硬件独立立项。保留 Git、CAD、候选、失败证据、原始数据和 Demo2A 基线。归档位置及已验证清单见 [工作区治理](WORKSPACE-CONSOLIDATION-20261125.md)。

## 独立逻辑接口 v0.1.0

版本标识分别是 `egomotion.ust@0.1.0`、`egomotion.ucr@0.1.0`、`egomotion.uei@0.1.0`。这是逻辑合同版本。实现优先复用现有结构，在新派生物的 manifest 登记各自版本和输入引用。每个接口独立升级和验证。保持 Demo1Frame v1、Hand Token v2（CRC16-MODBUS、canonical-20、FK21、TLV、拒绝 GLOBAL_WRIST）及既有 Observation 语义。

- **UST** 按源记录设备、profile、原包引用与哈希、原生 tick/单位/采样语义、设备序号及独立主机序号、时钟身份、epoch、主机单调接收时刻、原协议 CRC 状态、有效性及原因。物理重开、确认复位和不明回绕分段。无 CRC 与 CRC 失败分别表示，归档 SHA 与传输 CRC 独立。时间映射作为派生物记录版本、适用 epoch、配对事件、误差与不确定度。T0 仅主机接收关联，T1 另有可重放原生 tick，T2 通过独立配对事件及留出残差验证跨钟映射，T3 另实测触发边沿到曝光/扫描的延迟、抖动和有效窗口。逐源、逐关系标级。USB 接收时刻始终保留接收语义。阵列记录扫描起止或缺失，行列时序有证据才填。
- **UCR** 原生矩阵分开保存并保留布局、单位、taxel→部位映射、标定 ID/SHA、有效掩码与 UST 引用。派生接触区、起落事件、相对量和置信/不确定度分别版本化，保留阈值、滞回、时间窗及输入范围。缺失用 null/掩码，无接触用有效的 false。压力、剪切、滑移与物理力仅按独立标定/真值支持的字段提供。16×16 与 16×32 在接触区/事件层比较，保留两种布局的原值与顺序。
- **UEI** 声明人手、目标本体、坐标系、SE(3) 变换及标定、观测/状态/动作空间、关节顺序、单位、模型哈希和反馈来源。复用 PoseSource、PoseSample、clutch、SO101Projector 及 LeRobot adapter。SO-101 是五关节＋独立夹爪。记录门禁结论和拒绝原因。丢标、过期、坐标/标定或 epoch 失配进入既有 HOLD/FAULT，只有 ENGAGED 可产生新的动作。离线目标与真实反馈分别登记。

实现映射：EgoGlove 的 `scripts/demo2a_recorder.py` 及独立 USB/相机探针保存最靠近源的记录，`scripts/demo2b_pose_source.py` 与 `scripts/demo2b_clutch.py` 管姿态及门禁，`sdk/lerobot_teleoperator_egoglove/` 管适配。新需求先用可重放侧车验证。视频、阵列和位姿分别保存，训练导出使用显式时间关联和掩码，学习式编码放在派生层。

## 活动 SOP

1. 核当前 HEAD/dirty、设备和唯一 reader。为新采集建立新目录和 epoch，保存来源、固件/SDK、标定、布局、原包及哈希。退出后用离线入口复核，按 PASS/FAIL/UNKNOWN 记录能力，保留失败原因。
2. 用同一任务作单变量对照。升级传感器前提供下游收益、重复性、校准/更换成本和每有效小时成本。样本不足时继续原有易维护路径。新 PCB/FPC 可作为独立有界探针，量产与下单独立审批。
3. 相机外触发保持断开，直至实际 SKU 接口电气和时序测量可审查。实机执行继续沿用 clutch、HOLD/FAULT、急停、外参与反馈资格。
4. 更新当前 HANDOFF、STATUS 和证据索引。阶段状态以实测交付为准。
