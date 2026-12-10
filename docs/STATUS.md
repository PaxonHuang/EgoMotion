# ADR-004 · 右食指 DP 16P 首件

## 2026-12-11 · 最新 Demo2B 状态

R02 停车待红队回读冻结，FPC R02 已在制造。当前里程碑、现物状态和审阅入口见 [12 月 11 日主线记录](ADR-004-DEMO2B-MILESTONE-20261211.md)。下文保留各日期的历史停点。

甲方已确认右食指 DP 4×4 FPC 和 AFE 首件切换 16P。现场已有实座，16P 纸样已交。插合及试戴待核，随后开双端独立副本。生产针表与制造资格待核。 [当前 PCB 工作入口](../../EgoGlove/docs/hardware/adr004-16p-first-article.md)

---

# 2026-12-08 ADR-004 · 触觉接口分工

甲方确认自研指部 16P 主力、OpenTac 原生 30P 大区及台架、8P 长期兼容小模块。接口架构已定，首件生产针表及 16P 实配待证。本轮仅记录，制造停车。 [现行 ADR](ADR-004-demo2b-mvp.md#2026-12-08-触觉无源接口分工)

---

# 2026-12-03 ADR-004 · 甲方实座回传与执行决策

T0 决定重采，新批次独立留证；12-02 冻结回放及联合录制／回放 PASS、8 ADC A/B FAIL 与同步限制继续留档。VIO 已选 Kalibr＋OpenVINS，Ubuntu x86_64 离线双目＋相机 IMU、稀疏特征 MSCKF 局部 VIO；资格 BLOCKED，分别验证标定、时基和丢跟踪。

单区 3×4 AFE-Lite 直接做原生 PCB/PCBA，2×2 面包板只承担断电核线及被动负载；旧四层 Rev A 冻结。右食指圆角 A 的 8P 实座纸样已实配，164 mm 为首样候选尾长；成品和制造资格待验。新旧 WiReSens 将按同配置重测。两台 EVT 优先交期，按任务开独立会话。

[甲方原始数值与会话范围](../../EgoGlove/HANDOFF.md#2026-12-03-adr-004--甲方实座回传与执行决策) · [12-02 冻结回执](../../../../evidence/data-first/adr004-evening-20261202/RECAP.md)

---

# 2026-12-02 ADR-004 · 晚间决策与下一停点

- **A · 数据**。首演冻结现有 60.012 s AR0234＋FlexiTac T0 回放，联合录制/回放 PASS，8 ADC A/B FAIL，VIO BLOCKED。独立复核固定载荷 A 平移与 B 对照，保留 3.19% 边界未确认和 1.503 s 相机最大接收间隔。
- **B · 台架**。Rev A 203 位号四层板留作桌面参考，制造 HOLD。12 月 3 日签收后核器件、转板和仪器。当前面包板四线、六对空载隔离和原 R2C2 实际端点待验。ADP-1128 裸板 16 路和已报隔离通过，装座待验，仅走旧 16P 支线。AFE-Lite 先参考、停车和 10 kΩ，后 ADS7042 实际转换、空角、强弱同列及同条件单/多 TIA 对照。
- **C · 原版与 FPC**。新 WiReSens 裸板同版人工焊接获准；核实两板关键料号、同固件/FPC/刺激，旧板原状保留。首抓 BLOCKED，待 nanoDLA 与板就绪后有界取 0x2F 第九拍。30P 直插 FAIL；一款 8P 圆角 3×4 先实印试戴，物理与制造 BLOCKED。
- **门禁**。异常停车、制造和刷写审批、旧 Core 四板 REJECTED / NOT_RELEASED、SO-101 离线、相机外触发断开及既有 UST/UCR/UEI 语义继续生效。

[晚间回执](../../../../evidence/data-first/adr004-evening-20261202/RECAP.md) · [冻结回放](../../../../evidence/data-first/adr004-global-execution-20261202/A/live-episode-T0.webm) · [交互现场](../../../../packages/handoff/adr004-bench-quick-guide-20261201/index.html) · [详细技术](../../../../packages/handoff/adr004-dz-bench-field-guide-20261201/index.html)

---

# 2026-12-01 ADR-004 · 并行会话收尾与红队待办

双区 AFE Rev A 的保存回读和标称逻辑模型已有证据，独立重导入、物理时序与板级反灌均 OPEN，PCB1 空白。R1 底板交付图纸与逐针表，当前 YD-ESP32-23 样板已记录全区 Flash 空白校验，采集镜像及实际底板针序仍待闭合。短线 2×2 交付刺激、探点、采购与记录表，S3 采集待料；佩戴纸样与 FPC 现场表齐备，打印、试戴与实配 OPEN。PulseView 已找到，nanoDLA 可用性与 WiReSens 0x2F 第九拍仍待实测。

下一轮先核收件和断电夹具，独立核 Rev A 与 S3 采集合同。机械实配可并行。完整双区及 G431 对照、布局和制造等待各自门禁。原版采集沿 ADR-004 独立推进，Core 四板 REJECTED / NOT_RELEASED，SO-101 离线，外触发断开。

[九项红队待办](ADR-004-REVIEW-BACKLOG-20261201.md) · [EgoGlove 交接](../../EgoGlove/HANDOFF.md) · [审阅包与归档](WORKSPACE-INDEX.md#2026-12-01-审阅包与归档)

---

# 2026-11-30 ADR-004 · 台架实物盘点与并行测序

[Data-First 工作区与证据导航](WORKSPACE-INDEX.md)

操作者确认 nanoDLA、DM40B 和探头就绪，4×4 转接板未签收、最快今晚，暂无可上电 AFE。WiReSens 原板独立恢复 0x2F 第九拍诊断，继续官方固件、2×4.7 kΩ、FFC 断开。现有上拉原流本轮复放仍零有效扫描，原版采集及 A/B 继续走 ADR-004。双区主线先备独立夹具、2×2 可通电 AFE 与外置 ADS7042，试戴纸样独立核手背、尾线和腕部净空。夹具断电验收后 S3 做最小用例，再用 G431 复用同一 AFE 和 ADC。实测、连接器配合及制造放行仍 OPEN。双区 PCB1 空白，83.82 × 59.94 mm 旧有源台架 HOLD。Core 四板 REJECTED / NOT_RELEASED，SO-101 离线，外触发断开。

[EgoGlove 交接](../../EgoGlove/HANDOFF.md) · [嘉立创工件与实物索引](../../EgoGlove/docs/research/index.md#adr004-eda-artifacts) · [本轮证据](../../EgoGlove/docs/research/index.md#2026-11-30-仪器到货与台架准备) · [ADR-004](ADR-004-demo2b-mvp.md)

---

# 2026-11-30 ADR-004 · 双区 Tactile-Node 研发候选

甲方批准拇食各 3×4、手背八路固定 TIA/后 MUX、前臂共享 MCU。旧 4×4 台架 HOLD，保留原生检查点。独立 EasyEDA Pro V4 候选已保存重开 8 页，563 脚和 90 网对账，原生 DRC 零错误、63 条网名警告。EgoGlove 同时交接离线台架复算和 1:1 试戴纸样。薄膜量程、夹具上电、失电和 ARM、G431 实际引脚、试戴尾长及账号实际核价待现场。布局和制造未放行。

原版 FlexiTac/Camera201/WiReSens 保持独立，最新离线回放的 WiReSens 原流仍 0 扫描，待被动核对 0x2F 第九拍。保留 UST/UCR/UEI 和原始扫描语义，Core 四板 REJECTED / NOT_RELEASED，SO-101 离线，外触发断开。

[EgoGlove 交接](../../EgoGlove/HANDOFF.md) · [证据](../../EgoGlove/docs/research/index.md#2026-11-30-tactile-node-双区候选) · [ADR-004](ADR-004-demo2b-mvp.md)

---

# 2026-11-30 ADR-004 · Tactile-Node 分区提案待独立红队

甲方团队放宽传感片形态约束。自研路线待独立红队重排，旧 4×4 台架大板停在已保存/重开摆位。原版 WiReSens/FlexiTac/Camera201 对照和 ADR-004 阶段边界继续适用。当前建议先用一款被动 3×4 FPC 做同款拇食 24 点、手背独立两组扫描和前臂共享 MCU。首次优先用纸样和已有夹具推翻或支持当前排序。

[方案与证据](../../EgoGlove/docs/hardware/adr004-tactile-node-modular-review.md) · [下一会话](../../EgoGlove/docs/hardware/adr004-tactile-node-next-session.md) · [ADR-004](ADR-004-demo2b-mvp.md)

---

# 2026-11-30 ADR-004 · Tactile-Node 4×4 PCB 摆位候选

S3 优先，G4 通过各自的线束复用同一 AFE 和外置 SPI ADC。六页原理图与 PCB1 已原生同步，128 个器件、419 脚/焊盘及 23 NC 对账。双层板摆位保存重开，83.82 × 59.94 mm。原理图原生 DRC 0 fatal/error、50 warnings。严格 PCB DRC 396 条未连焊盘、69 网全待布，等摆位确认。薄膜、夹具、连接器实配、上电/复位/掉电及制造放行 OPEN。保留 UST/UCR/UEI 和原生扫描语义。

WiReSens FPC DFM 和报价继续走独立交接。转接板、nanoDLA 以操作者 11-30 中午预计到货为准。旧四板 REJECTED / NOT_RELEASED，SO-101 离线，外触发断开。

[EgoGlove HANDOFF](../../EgoGlove/HANDOFF.md) · [原生候选与回读](../../EgoGlove/docs/research/index.md#2026-11-30-tactile-node-摆位候选)

---

# 2026-11-29 23:10 ADR-004 · FPC 核价与 PCB 接力

同版 FPC ECO CAM 在嘉立创下单助手选双面 0.11 mm、黄膜、沉金、底面 0.225 mm PI。甲方报告已核价及工程确认。5 片预估 ¥150，经本单券减免至 ¥0、选中快递包邮，3–4 天。网页通用 PCB DFM 几何筛查已回传，成品尾端公差、PI 后伸、顶丝印处理和现场实配仍 OPEN。

新会话优先做 Tactile-Node 独立 4×4 台架 PCB 候选，复用原生列 AFE 检查点，先连通共用控制、参考与行驱动。S3 优先，G4 共用 AFE 和外置 SPI ADC。旧四板 REJECTED / NOT_RELEASED，SO-101 离线，外触发断开。

[EgoGlove 新会话接力](../../EgoGlove/HANDOFF.md) · [FPC 核价及 DFM](../../EgoGlove/docs/hardware/adr004-4x4-fpc-dfm.md#11-29-深夜嘉立创回传)

---

# 2026-11-29 ADR-004 · AFE 与 FPC ECO

S3 优先、G4 共用外置 SPI ADC 的 4×4 列 AFE 已有独立 EasyEDA Pro V4 原生工程，`04_COL_AFE` 明确保存后重载，54/54 脚对账。原理图候选含固定增益 TIA、列 MUX、缓冲、ADC、四个模拟测点。供电／驱动／复位完整页、真实薄膜量程和布局冻结 OPEN。保留原生全扫描、序号、起止 tick、CRC、有效掩码以及 UST/UCR/UEI 边界。

独立 4×4 FPC ECO 已保存重开及本地导出 CAM，32/32 铜路、8 NC、原生严格 DRC 零项。CAM 见 20 个 Ø0.30/0.55 mm 换层孔和两个 R0.20 mm 尾角。PI 后缘、实际软板工艺 DFM、首件与费用待核。转接板和 nanoDLA 据甲方预计 11-30 中午到，断电夹具、0x2F 第九拍及原版 B 侧待现场。旧四板 REJECTED / NOT_RELEASED，SO-101 离线，外触发断开。

[EgoGlove HANDOFF](../../EgoGlove/HANDOFF.md) · [pin map 与 AFE](../../EgoGlove/docs/hardware/adr004-tactile-node-candidate.md) · [FPC ECO](../../EgoGlove/docs/hardware/adr004-4x4-fpc-dfm.md)

---

# 2026-11-29 ADR-004 · 下轮本地绘制

下一会话启动 Tactile-Node 原生 EasyEDA Pro V4 原理图候选。S3 优先、G4 同 AFE 对照、固定增益 TIA。首轮交逻辑 pin map、可追溯 BOM 候选与保存重开回读。按实际电气、机械与工艺数据冻结布局。WiReSens 原板 B 侧和 4×4 夹具独立推进。

[新会话入口](../../EgoGlove/docs/hardware/adr004-tactile-node-next-session.md) · [台架](../../EgoGlove/docs/hardware/adr004-tactile-node-bench.md)

11-29 DFM 已导出，4×4 FPC 未下单。按当前报告，20 孔的约 0.10 mm 孔环触发 80 条危险；PDF 50 条裸线头警告集中在叉指区，最终 CAM 仍要逐点核销。尾窗已盖住约 0.60 mm 铜指根，背 PI 后伸约 0.25 mm。先做孔环、尾端最小改版，用实际软板工艺复跑并确认成本与实配。 [DFM 审阅](../../EgoGlove/docs/hardware/adr004-4x4-fpc-dfm.md)

---

# 2026-11-29 ADR-004 · 转接候选与离线台架

**排程复核。** 保留手形转接表，混搭暂缓。WiReSens 七条选定路径断电导通由操作者报告，ACK 待测。4×4 FPC 未下单，转接 PCB 与 nanoDLA 预计 11 月 30 日下午到货。可并行推进 Tactile-Node 逻辑 pin map 与 AFE 子页。冻结整板布局等独立夹具、电气与机械接口实测。[台架设计顺序](../../EgoGlove/docs/hardware/adr004-tactile-node-bench.md#原型设计顺序)

已交付 WiReSens 手形 FPC → FlexiTac V2／Nano 逐针表、接线草图和最小测序。Gerber 验证 32 条设计铜路并推导 169 个露铜交叉，实物针序、混搭电气兼容及身体坐标待验。FlexiTac 原 16×32 帧留存，16×16 作为 UCR 派生并保留掩码。原板 B 侧仍待恢复有效扫描。离线复放和 10 项 WiReSens 协议回归可在 nanoDLA 到货前重复运行，实际 0x2F ACK 等首轮被动抓包。

S3/G4 共同接口与预算已记录。同阵列、4×4 实配和 OpenTac 平盖／凸盖对照待硬件。保持 UST/UCR/UEI，旧四板 REJECTED / NOT_RELEASED，SO-101 离线。

[EgoGlove HANDOFF](../../EgoGlove/HANDOFF.md) · [逐针表与测序](../../EgoGlove/docs/hardware/adr004-wiresens-flexitac-bench.md) · [执行矩阵](../../EgoGlove/docs/demo2b-mvp-execution.md#11-29-手形-fpc-与离线台架)

---

# 2026-11-28 ADR-004 · 19.8 g 双源实采

FlexiTac V2 原板与 Camera201 的固定载荷实采及原流回放 PASS。操作者实秤报告 19.8 g，2 枚一元＋2 枚五角。两段独立 epoch 得到双眼五次动态放取和 11.20 s 静载。1,956 张原始像素文件 SHA-256 复验。五次动态松手窗口都有触觉响应。现有阈值在 T0 的加载／释放匹配为 3/5、4/5，物理同步与绝对力待测。错载、散币和过短静载不计入结果。

WiReSens 保持两颗 4.7 kΩ 与断开的 FFC，等待 DLA 直接定位 0x2F。B 侧 A/B 仍 BLOCKED。SO-101 离线，旧四板 REJECTED / NOT_RELEASED。

[EgoGlove HANDOFF](../../EgoGlove/HANDOFF.md) · [执行矩阵](../../EgoGlove/docs/demo2b-mvp-execution.md#11-28-flexitac-固定载荷) · [证据索引](../../EgoGlove/docs/research/index.md#2026-11-28-flexitac-固定载荷)

---

# 2026-11-28 ADR-004 接力停点

Windows 并线 EDA 证据已纳入活动索引。Ubuntu 独立恢复的 WiReSens 4×4 转接板与阵列 FPC 分别复验 16/16、32/32 铜路。据甲方，转接板已通过嘉立创 DFM 和订单审核，预计 11 月 30 日到货。FPC 铜层、OpenTac 迁移副本和连接器补丁留在实验包。实配与原板 A/B 分别待收板及恢复有效扫描。后续样板按[嘉立创打样成本策略](../../EgoGlove/docs/hardware/jlc-prototype-cost.md)核常规工艺、券资格和到手成本。

下一轮先做 FlexiTac + Camera201 固定载荷，已有联合离线回放与 11 项相关回归通过。WiReSens U9 1→2 脚 3.32 V，保持两颗 4.7 kΩ 和断开的 FFC，等待预计 11 月 30 日上午到货的 nanoDLA 抓 0x2F。装配空载与两板 A/B 仍 BLOCKED。

[EgoGlove HANDOFF](../../EgoGlove/HANDOFF.md) · [证据索引](../../EgoGlove/docs/research/index.md)

---

# 2026-11-28 WiReSens 排障停点与主线

甲方实测 Feather 到 U9 的 SDA/SCL 为 0.81/1.89 Ω，确认 U9 方向并已装两颗 4.7 kΩ。WiReSens 直接 ACK 待测，装配空载与 A/B BLOCKED。先量 U9 实际 1–2 脚供电并抓 J3 的 0x2F，按波形定位。主线先做 FlexiTac 固定载荷单板及 Camera201 复用，已有联合记录清单完整性和相关回归 11/11 PASS。

---

# 2026-11-28 WiReSens 外部上拉复测

FAIL 外加上拉且断开 FFC 后，甲方实测 SCL/SDA 各 3.32 V。原固件冷启动 8 s，25 次 MCP4018 初始化错误，0 触觉包、0 扫描。直接 ACK 未测。BLOCKED WiReSens 装配空载与原板 A/B。下一步补测 Feather 实际焊脚至 U9 引脚的导通并核 U9 料号、方向和焊点，再在 J3 被动抓 0x2F 地址交易。

---

# 2026-11-28 WiReSens I²C 排查与空载复录

甲方确认初代 HUZZAH32、J3 到 U9 的导通和供电。J3 上电 SCL 3.28 V、SDA 3.29 V、3V3 3.32 V，断电各线到 3V3 为 94.83 / 115.2 kΩ，未见低千欧级外部上拉。原固件复录 8 s 仍有 27 次 MCP4018 初始化失败，0 触觉包。直接 ACK 待测。

FlexiTac 8 s 空载回放 PASS，625 个边界确认帧，值均为零。两块板及 25 mm 硬币压头已到位。固定载荷 A/B 等 WiReSens 上拉对照及接回 FFC 后空载出帧。

[EgoGlove HANDOFF](../../EgoGlove/HANDOFF.md) · [证据索引](../../EgoGlove/docs/research/index.md)

---

# 2026-11-28 WiReSens 烧录与空载

PASS 官方 noCalibrate 烧录、4 MiB 完整回读和四段镜像一致性。FAIL WiReSens 空载 8 s，MCP4018 初始化未通过，0 触觉包。BLOCKED 同工况 A/B，先核 Feather 修订、J3 供电/上拉/ACK 并复录 WiReSens，待 FlexiTac 与压头返台架后做分板对照。

[EgoGlove HANDOFF](../../EgoGlove/HANDOFF.md) · [执行矩阵](../../EgoGlove/docs/demo2b-mvp-execution.md#11-28-wiresens) · [证据索引](../../EgoGlove/docs/research/index.md) · [Notion Hub](https://app.notion.com/p/4248c48ddd3581b98f9df548a0b6ae1f)（本轮增量已同步并回读）。

---

# 2026-11-28 WiReSens 烧录前核验

PASS 16×16 Feather 板型核对、GPIO19 ADC 片选对账、Ubuntu 枚举和 4 MiB 原 Flash 备份。BLOCKED 旧 Arduino 镜像替换确认、WiReSens 空载短录、两套原板固定载荷 A/B。4×4 行列和实测外参暂缓。HaMeR 权重书面许可待核。

[EgoGlove HANDOFF](../../EgoGlove/HANDOFF.md) · [执行矩阵](../../EgoGlove/docs/demo2b-mvp-execution.md#11-28-wiresens) · [证据索引](../../EgoGlove/docs/research/index.md) · [Notion Hub](https://app.notion.com/p/4248c48ddd3581b98f9df548a0b6ae1f)（本轮增量已同步并回读）。

---

# 2026-11-26 ADR-004 实录与门禁

FlexiTac V2 原板串流及与 Camera201 的联合采集/离线回放 PASS。调整摆位后双眼复核 5/5 接触/释放，主机接收时钟 T0。WiReSens 短录与同工况 A/B BLOCKED。OpenTac 4×4 参考板与 TPU、EDA Pro 原生测试工程、SO-101 native 软件测试 PASS。实际腕部外参、4×4 现有读出实测、制造放行保持 BLOCKED。两个活动分支 HEAD 与交接一致，目标远端引用未返回（两仓 ls-remote exit 2）。

[执行矩阵](../../EgoGlove/docs/demo2b-mvp-execution.md) · [证据索引](../../EgoGlove/docs/research/index.md) · [Notion Hub](https://app.notion.com/p/4248c48ddd3581b98f9df548a0b6ae1f)（本轮增量已同步并回读）。

---

# 2026-11-26 Demo2B MVP 战略决定生效

旧 11 IMU-Core 四板 REJECTED / NOT_RELEASED。按 [ADR-004](ADR-004-demo2b-mvp.md) 推进 MVP、Demo2B、Demo2C、Demo3 及 UST/UCR/UEI 版本合同。当前执行及证据见 [EgoGlove HANDOFF](../../EgoGlove/HANDOFF.md)。

---

# 2026-11-26 AR0234 桌面外参与取放

已定位旧回放右眼长丢标，完成四组桌面 ChArUco 候选外参与一次操作者确认完成的取放，240/240 帧离线回放，89/240 帧生成候选桌面系腕标轨迹。机器人基座与腕标安装外参 OPEN，新录制离线门禁 154 tick、零条目标，实机执行为零。外触发断开，旧四板继续 PAUSED_RESEARCH / NOT_RELEASED。执行入口为 [EgoGlove HANDOFF](../../EgoGlove/HANDOFF.md)。

---

# 2026-11-25 首个真实取放回放

方案 B 已验收。39 组历史资产归档并通过 145,850 个文件项 SHA 比对，四板冻结清单 67,119 项从兼容路径复验通过。归档后本机净增 13.44 GiB 录制前可用空间。

AR0234 录制蓝莓干瓶子取放 3 段、720 帧，全部离线回放。操作者和视觉复核确认第三段完成。ID 0 在固定支架上，腕位姿及机器人外参资格 OPEN。任务主线回到 AR0234 真实采集和现有 dry-run，机器人实机未执行。

当前入口为 [EgoGlove HANDOFF](../../EgoGlove/HANDOFF.md)。

---

# 2026-11-25 AR0234 眼序与工作区治理

外触发板已断开。四段共 80 个真实 NV12 回调通过哈希回放。物理遮挡与左/中/右三位置一致支持 SDK 左半幅对应 K1、右半幅对应 K2。完整标定、真实 episode 与 IMU 时间资格 OPEN。四板继续 PAUSED_RESEARCH / NOT_RELEASED。

[工作区整合提案](WORKSPACE-CONSOLIDATION-20261125.md) 方案 B 已验收。39 组历史资产迁至 WD，新增 13.44 GiB 可用空间。活动执行入口为 `/home/EchoGloveHugeProjects/worktrees/data-first/EgoGlove/HANDOFF.md`。
---

# 2026-11-25 AR0234 复录

32 帧真实 SDK 原流通过离线回放。现有静态标记支持左半幅对应左眼，正式眼路与标定仍待单眼遮挡和多位置靶标。真实交互 episode OPEN。现行入口为 `/home/EchoGloveHugeProjects/worktrees/data-first/EgoGlove/HANDOFF.md`。

---

# 2026-11-25 甲方决定与实测

Demo2A 整套硬件接入暂停。P0 先以 AR0234 独立 USB 推进，12 个真实 NV12 回调已通过离线校验。WiReSens 组装贴焊完成，未烧录。Demo2B 暂不考虑全指 IMU 加 PaXini 路线。EMF 和磁编码器均可参与后续有限对照，以技术与成本可控、独立真值、重复性和任务收益决策。四板继续 PAUSED_RESEARCH / NOT_RELEASED。执行入口 `/home/EchoGloveHugeProjects/worktrees/data-first/EgoGlove/HANDOFF.md`。

---

# 2026-11-24 Data-First 当前执行状态

- Demo2B EVT-A 四板 **PAUSED_RESEARCH / NOT_RELEASED**。11-20/23 Core 续布交接失效。恢复条件见 [ADR 候选](ADR-003-data-first-architecture.md)。
- 首阶段优先现有 Demo2A 六路 IMU、PaXini、视觉真实桌面示教与回放。当前 USB 设备未枚举，真实首录 OPEN。SO-101 五关节加独立夹爪，仅离线合成 dry-run 已验证，实机 OPEN。
- 当前唯一执行入口为 `/home/EchoGloveHugeProjects/worktrees/data-first/EgoGlove/HANDOFF.md`。EgoMotion 维护 ADR 与合同，EgoGlove 维护实现和索引。两个本地研究 worktree 的分支均为 `research/data-first-architecture-20261124`。

---

# EgoMotion — Source of Truth

> 日期：2026-08-19
> 权威等级：本文件是跨仓真相源。冲突时以"当前真实代码 > Git 状态 > 最新架构文档 > 历史文档"为准。
> 上一级：`README.md`。矩阵：`DOC_MATRIX.md`。

本文件区分六种状态：**Current / Planned / Proposed / Historical / Research / Deprecated**。

---

## 概念关系图

```
EgoMotion (umbrella, 本仓)
  │  上层基础设施方向: 采集/标定/同步/标准化/导出/遥操作
  │
  ├─ EgoGlove (implementation repo, github.com/PaxonHuang/EgoGlove)
  │     │  ESP32 手部智能层实现
  │     ├─ firmware/lite  (PlatformIO+Arduino, M2 已验证: 单 IMU + Madgwick)
  │     ├─ firmware/pro   (native ESP-IDF, Demo1 目标; Phase 1B 代码/build 级完成, **NOT HW-verified**)
  │     ├─ firmware/shared (HKVT-M3A driver [Phase 1A ✅], Hand Token v2)
  │     ├─ docs/V7 (战略冻结 D1-D12, 系统架构, 双表示层)
  │     ├─ docs/V8 (Human Motion Infrastructure 语义层 proposal)
  │     └─ relay (Python FastAPI, Hand Token codec, OpenXR adapter)
  │
  └─ third-party-deepresearch (独立仓, 非子模块)
        研究底稿: research/ + paper/ + repo/(gitignored)

Demo1 = 当前硬件验证里程碑 (EgoGlove/firmware/pro):
  ESP32-S3 + 11×LSM6DSV16X + 3×HKVT-M3A → 统一 acquisition timeline → USB
```

---

## Current（真实实现，有代码 + 测试）

| 项 | 位置 | 证据 |
|---|---|---|
| HKVT-M3A driver (protocol + 状态机 + 校准, transport-injected 纯 C) | `EgoGlove/firmware/shared/hkvt_m3a.{h,c}` | commit `f29f398`; 16 host 单测 PASS |
| Hand Token v1/v2 codec (CRC16-MODBUS, f16, TLV, canonical-20, FK21) | `EgoGlove/firmware/shared/hand_token.{h,c}` | 88 host 单测 PASS; golden frames |
| Lite LSM6DSV16X driver (120Hz ±4g/±2000dps, WHO_AM_I=0x70) | `EgoGlove/firmware/lite/lib/LSM6DSV16X/` | M2 已验证; host 单测 PASS |
| Lite Madgwick AHRS + LiteSensorManager | `EgoGlove/firmware/lite/lib/{Madgwick,LiteSensorManager}/` | M2 已验证 |
| relay Hand Token codec + OpenXR ingest adapter | `EgoGlove/relay/` | 单测 PASS |
| ADR-001 仓库拓扑 / ADR-002 传感器总线拓扑 | `EgoGlove/docs/superpowers/specs/adr/` + 本仓 `docs/` | committed |
| HKVT-M3A datasheet (V2.1 Canonical, opcode 0x03/0x1A 修正) | `datasheet/HKVT-M3A_M3A-T_V2.1_Agent_Canonical.md` | CBM indexed |

**NOT HARDWARE VERIFIED（即便代码已写，真机行为未测）**：
- HKVT opcode 0x03/0x1A 真机有效 🔬
- HKVT 200Hz 真机 / NACK+STOP 真机 🔬
- Lite on-device 120Hz / 漂移 <3°（M2 验收清单，需硬件）🔬
- 2×TCA9548A 拓扑（无 PCB pinmap）🔬
- sync_error <1ms（工程目标，非已验证事实）🔬

---

## Planned（已决定，未实现）

| 项 | 位置（计划） | 状态 |
|---|---|---|
| Demo1 firmware/pro native ESP-IDF 工程 | `EgoGlove/firmware/pro/` | ✅ 已建 (Phase 1B); build OK; **NOT HW-verified** |
| Phase 1B: 单颗 LSM6DSV16X driver (ESP-IDF) | `EgoGlove/firmware/pro/` | ✅ 代码/build 级完成; **硬件验证 OPEN** |
| Phase 1C: 11×LSM6DSV16X acquisition @200Hz | 同上 | 未开始 |
| Phase 1D: 3×HKVT + 11×IMU 统一 raw stream | 同上 | 未开始 |
| HKVT esp-idf_i2c_adapter (真实 I2C transaction) | `EgoGlove/firmware/pro/components/` | 未开始; protocol 层已就绪 |
| TCA9548A driver (I2C mux) | 同上 | 未开始; ADR-002 baseline |
| EgoMotion 伞仓脚手架 | 本仓 | 本轮建立（占位） |

---

## Proposed（设计提案，未定案/未实现）

| 项 | 位置 | 状态 |
|---|---|---|
| V8 Human Motion Infrastructure 语义层（Observation/Coordinate/Episode/Provenance 四模型） | `EgoGlove/docs/V8/` | **Architecture proposal only**，明确不改 Hand Token v2/canonical-20/wire |
| ADR-002 拓扑 C（11×SPI + HKVT I2C） | `EgoMotion/docs/ADR-002` | future hardware revision candidate，非 Demo1 baseline |
| 紧凑 I2C 拓扑 B（双地址减 mux） | 同上 | 不推荐（扩展性差），仅记录 |

---

## Historical（历史版本/竞赛版本，保留不删，不作当前真相）

| 项 | 位置 | 说明 |
|---|---|---|
| EchoGlove 挑战杯项目（"手语翻译·手势动作捕捉·3D 渲染物联网手套"） | 历史 BP/竞赛材料 | 项目演进历史，非当前产品定义 |
| 早期 BP 市场数据/准确率/成本/用户数/政策 | BP V2/V2.1 等 | `HISTORICAL / CONTEST MATERIAL`，不迁入技术 README |
| EchoGlove-SLR-MOCAP-Beta (V5/V6 Flex+IMU 双手) | 兄弟目录 archive | 只读参考，固件代码参考但不直接迁入 |
| EchoGlove-SLR-MOCAP-Alpha (Hall+IMU) | 同上 | 只读硬件演进参考 |
| EchoGlove-SLR-MOCAP-Portal-old | GitHub archived | — |
| V6/V7 早期文档 | `EgoGlove/docs/V7/` 之前版本 | V7 monorepo 取代 Beta/Alpha |
| Graphify 输出 | `EgoGlove/graphify-out/` | 历史生成物，不再作为默认智能层（CBM 替代） |

---

## Research（研究底稿，默认 RESEARCH，不重写除非有新 source of truth）

| 项 | 位置 | 状态 |
|---|---|---|
| research/ 9+1 主题原理文档（信号链/IMU 融合/Hand Token/L1-L3/训练量化/NLP/FK/dex-mocap） | `third-party-deepresearch/archive/20261126/research/` | RESEARCH; 依据生产设计 + 当前代码 |
| paper/ arxiv 论文笔记 | `third-party-deepresearch/paper/` | RESEARCH |
| repo/ 第三方开源仓库参考 | `third-party-deepresearch/repo/` | gitignored; 从上游重新获取 |
| advicebyAI/ 头脑风暴参考 | `third-party-deepresearch/archive/20261126/advicebyAI/` | RESEARCH（归档） |

---

## Deprecated（明确废弃）

| 项 | 说明 |
|---|---|
| HKVT opcode 0x01 (read) / 0x04 (set address) | 早期 datasheet 错误版本；统一为 0x03 / 0x1A（2026-08-17 修订，以原厂手册为准，待 HW 验证） |
| EgoGlove 内 `docs/BP/` / 顶层 `BP/` | 早期路径；2026-08-14 起 BP 资产统迁至独立 **private** 仓 [`PaxonHuang/BP`](https://github.com/PaxonHuang/BP)，产品仓不再保留任何 BP 文件。产品仓内 `docs/BP/` 于 commit `5c49638` 删除；worktree 副本与 `docs/business/` 双备份已于 2026-08-19 清理 |
| Arduino 作为核心 acquisition framework | Demo1 以 native ESP-IDF 为准；Lite 保留 Arduino 仅作已验证 M2 |

---

## 关键概念定义

- **EgoMotion**：上层基础设施方向（本伞仓）。不是公司名、不是已上市产品。
- **EgoGlove**：实现仓。ESP32 手部智能层，含 Lite/Pro 双产品线。
- **EchoGlove**：早期挑战杯项目名。HISTORICAL。
- **Demo1**：当前硬件验证里程碑（ESP32-S3 + 11 IMU + 3 HKVT）。
- **firmware/pro**：EgoGlove 内 Demo1 固件正式位置，native ESP-IDF。
- **Phase 1A**：HKVT-M3A minimal driver（✅ 软件层完成）。
- **Phase 1B**：单颗 LSM6DSV16X driver（代码/build 级完成，`EgoGlove/firmware/pro/`；**真实硬件验证 OPEN**）。
- **V8**：Human Motion Infrastructure 语义层 proposal（4 模型），不改 Hand Token。
- **HKVT-M3A**：3 轴力触觉传感器，200Hz I2C，默认 0x0A，opcode 0x03/0x1A（待 HW 验证）。
- **LSM6DSV16X**：6 轴 IMU，Lite 已用单颗 @120Hz，Demo1 需 11 颗 @200Hz。
- **Hand Token v2**：跨产品线 wire contract（canonical-20 + FK21 + TLV），冻结，不改。
- **canonical-20**：Hand Token v2 解码后冻结旋转拓扑，非 V8 新 schema。
