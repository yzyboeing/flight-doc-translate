# FCOM 场景：燃油、液压、起落架与警告系统

> 来源：同版次中英文 737NG FCOM 本地逐页对照（去身份化）。英文待译原文决定事实；本模块只提供同系统、同文体下的等义措辞。状态和把握度按 `source_authority.md` 的对照状态执行。“首选中文”在“已对齐／等义对照”条目中取自中文版实际用法；“备选中文”可能是行业常见说法，不代表中文版出现过。

## 适用场景

燃油泵、交输、虹吸供油、加油和放油、油量指示；A／B 与备用液压系统、动力转换组件、渗漏；起落架收放、人工放起落架、前轮转弯、刹车和防滞、自动刹车、停留刹车、空／地系统；主警告和主警戒、音响警告、构型警告、近地警告、风切变、TCAS、跑道识别与咨询系统。

## 高复用术语与搭配

| English | 首选中文 | 备选中文 | 技术对象 | 文档类型 | 阶段／系统 | 典型搭配 | 使用边界 | 状态 | 把握度 |
|---|---|---|---|---|---|---|---|---|---|
| fuel pumps | 燃油泵 | 油泵 | 系统组件 | FCOM | 燃油 | Each fuel tank uses two AC powered fuel pumps | — | 已对齐 | 高 |
| main tank | 主油箱 | — | 油箱 | FCOM | 燃油 | main tanks No. 1 and No. 2 | — | 已对齐 | 高 |
| center tank | 中央油箱 | 中油箱 | 油箱 | FCOM | 燃油 | center tank pumps | — | 已对齐 | 高 |
| suction feed | 虹吸供油 | 抽吸供油 | 供油方式 | FCOM | 燃油 | Suction Feed | 中文版统一作“虹吸”（技术上为抽吸），同一译本内统一 | 等义对照 | 中 |
| bypass valve | 旁通活门 | — | 活门 | FCOM | 燃油 | main tank bypass valve | — | 已对齐 | 高 |
| crossfeed valve | 交输活门 | — | 活门 | FCOM | 燃油 | Fuel Crossfeed | 与 CROSSFEED 选择器分开 | 已对齐 | 高 |
| fuel scavenge jet pump | 回油引射泵 | — | 系统组件 | FCOM | 燃油 | Center Tank Fuel Scavenge Jet Pump | — | 已对齐 | 高 |
| spar fuel shutoff valve | 翼梁燃油关断活门 | — | 活门 | FCOM | 燃油 | Spar Fuel Shutoff Valve Operational Check | 与发动机燃油活门分开 | 已对齐 | 高 |
| manual defueling valve | 人工放油活门 | — | 活门 | FCOM | 燃油 | The manual defueling valve interconnects … | — | 已对齐 | 高 |
| fueling station | 加油装置 | 加油站位 | 地面设备 | FCOM | 燃油 | interconnects the engine feed system and the fueling station | — | 等义对照 | 中 |
| tank to tank transfer | 油箱间燃油传输 | — | 燃油操作 | FCOM | 燃油 | defueling and tank to tank transfer | — | 已对齐 | 高 |
| fueling/defueling/ground transfer | 加油／放油／地面传输 | — | 燃油操作 | FCOM | 燃油 | Fueling/Defueling/Ground Transfer | — | 已对齐 | 高 |
| usable fuel | 可用燃油 | — | 油量 | FCOM | 燃油 | Fuel Tank Location and Capacities (Usable Fuel) | 不写入具体容量数值 | 已对齐 | 高 |
| fuel quantity indication | 燃油油量指示 | — | 指示 | FCOM | 燃油 | Fuel Quantity Indications | — | 已对齐 | 高 |
| fuel balance | 燃油平衡 | — | 燃油状态 | FCOM | 燃油 | Fuel Balance | — | 已对齐 | 高 |
| fuel low alert | 燃油低警戒 | — | 警戒 | FCOM | 燃油 | Fuel LOW Alert | — | 已对齐 | 高 |
| measuring sticks | 量油尺 | — | 地面设备 | FCOM | 燃油 | Fuel measuring sticks | — | 已对齐 | 高 |
| hydraulics | 液压 | — | 章节标题 | FCOM | 液压 | chapter title | — | 已对齐 | 高 |
| engine-driven pump | 发动机驱动泵 | — | 液压泵 | FCOM | 液压 | engine–driven pump output lines | 与电动马达驱动泵分开 | 已对齐 | 高 |
| electric motor-driven pump | 电动马达驱动泵 | 电动泵 | 液压泵 | FCOM | 液压 | electric motor–driven pump | — | 已对齐 | 高 |
| standby hydraulic system | 备用液压系统 | — | 系统 | FCOM | 液压 | Standby Hydraulic System | — | 已对齐 | 高 |
| power transfer unit (ptu) | 动力转换组件（PTU） | — | 系统组件 | FCOM | 液压 | PTU | — | 已对齐 | 高 |
| heat exchanger | 热交换器 | — | 系统组件 | FCOM | 液压 | passes through a heat exchanger | — | 已对齐 | 高 |
| standpipe | 竖管 | — | 系统组件 | FCOM | 液压 | a standpipe in the reservoir | — | 已对齐 | 高 |
| check valve | 单向活门 | — | 活门 | FCOM | 液压 | a check valve isolates the pump | — | 已对齐 | 高 |
| hydraulic leak | 液压渗漏 | 液压漏油 | 故障状态 | FCOM | 液压 | System A Hydraulic Leak | 中文版标题与正文“渗漏／漏油”并存 | 等义对照 | 中 |
| filter bypass lights | 油滤旁通灯 | — | 指示灯 | FCOM | 液压 | FILTER BYPASS Lights | — | 已对齐 | 高 |
| landing gear | 起落架 | — | 章节标题 | FCOM | 起落架 | chapter title | 部件与接地事件分开，见 FCTM 用法 | 已对齐 | 高 |
| landing gear lever | 起落架手柄 | — | 控制件 | FCOM | 起落架 | LANDING GEAR lever | — | 已对齐 | 高 |
| landing gear lever lock | 起落架手柄锁 | 手柄锁 | 机械部件 | FCOM | 起落架 | a landing gear lever lock prevents … | — | 已对齐 | 高 |
| override trigger | 超控扳机 | — | 控制件 | FCOM | 起落架 | Override Trigger | — | 已对齐 | 高 |
| manual gear extension | 人工放起落架 | — | 操作方式 | FCOM | 起落架 | Landing Gear Manual Extension | — | 已对齐 | 高 |
| landing gear transfer valve | 起落架转换活门 | — | 活门 | FCOM | 起落架 | Landing Gear Transfer Valve | — | 已对齐 | 高 |
| overcenter lock | 过中立锁 | 过中心锁 | 机械部件 | FCOM | 起落架 | held by an over-center lock | — | 已对齐 | 高 |
| nose wheel steering | 前轮转弯 | — | 系统 | FCOM | 起落架 | Nose Wheel Steering | — | 已对齐 | 高 |
| nose wheel steering wheel | 前轮转弯手轮 | — | 控制件 | FCOM | 起落架 | Nose Wheel Steering Wheel | — | 已对齐 | 高 |
| normal brake system | 正常刹车系统 | — | 系统 | FCOM | 起落架 | Normal Brake System | 与备用刹车系统成对 | 已对齐 | 高 |
| alternate brake system | 备用刹车系统 | — | 系统 | FCOM | 起落架 | Alternate Brake System | — | 已对齐 | 高 |
| antiskid protection | 防滞保护 | — | 系统功能 | FCOM | 起落架 | Antiskid Protection | — | 已对齐 | 高 |
| autobrake system | 自动刹车系统 | — | 系统 | FCOM | 起落架 | Autobrake System | — | 已对齐 | 高 |
| brake accumulator | 刹车储压器 | 刹车储压瓶 | 系统组件 | FCOM | 起落架 | maintained by the brake accumulator | 中文版正文“储压器”、目录“储压瓶”；同一译本内统一 | 冲突 | 中 |
| parking brake | 停留刹车 | — | 系统 | FCOM | 起落架 | PARKING BRAKE lever | — | 已对齐 | 高 |
| air/ground system | 空／地系统 | — | 系统 | FCOM | 起落架 | Air/Ground System Logic Table | — | 已对齐 | 高 |
| proximity switch electronic unit (pseu) | 接近电门电子组件（PSEU） | 近地电门电子组件 | 电子设备 | FCOM | 起落架 | PSEU light | proximity 指接近传感，不是“近地”（中文版作“近地电门”，易与 GPWS 混淆） | 冲突 | 中 |
| tail skid | 尾橇 | — | 机体部件 | FCOM | 起落架 | Tail Skid | — | 已对齐 | 高 |
| warning systems | 警告系统 | — | 章节标题 | FCOM | 警告 | chapter title | — | 已对齐 | 高 |
| master caution lights | 主警戒灯 | — | 指示灯 | FCOM | 警告 | MASTER CAUTION lights | caution 在系统灯语境作“警戒” | 已对齐 | 高 |
| system annunciator panel | 系统信号牌面板 | — | 指示面板 | FCOM | 警告 | System Annunciator Panel | — | 已对齐 | 高 |
| aural | 音响 | 声响 | 警告形式 | FCOM | 警告 | Various aural signals call attention to … | — | 已对齐 | 高 |
| clacker | 咔哒声 | — | 音响警告 | FCOM | 警告 | an aural warning for airspeed limits is given by a clacker | — | 已对齐 | 高 |
| intermittent horn | 间歇的喇叭声 | — | 音响警告 | FCOM | 警告 | takeoff configuration by an intermittent horn | 与 steady horn 成对 | 已对齐 | 高 |
| steady horn | 连续喇叭声 | 稳定的喇叭声 | 音响警告 | FCOM | 警告 | landing gear positions by a steady horn | 中文版作“稳定的”；steady 指持续不间断 | 风格候选 | 中 |
| takeoff configuration warning | 起飞构型警告 | 起飞形态警告 | 构型警告 | FCOM | 警告 | TAKEOFF CONFIG lights | 中文 FCOM 多作“形态”；按 SD-5 统一用“构型” | 已对齐 | 高 |
| mach/airspeed warning system | 马赫／空速警告系统 | — | 系统 | FCOM | 警告 | Mach/Airspeed Warning System | — | 已对齐 | 高 |
| stall warning system | 失速警告系统 | — | 系统 | FCOM | 警告 | Stall Warning System | — | 已对齐 | 高 |
| ground proximity warning system (gpws) | 近地警告系统（GPWS） | — | 系统 | FCOM | 警告 | GPWS | — | 已对齐 | 高 |
| look-ahead terrain alerting | 前视地形警戒 | — | 系统功能 | FCOM | 警告 | Look–Ahead Terrain Alerting | — | 已对齐 | 高 |
| terrain inhibit | 地形抑制 | — | 控制件功能 | FCOM | 警告 | TERR INHIBIT switch | — | 已对齐 | 高 |
| predictive windshear | 预测风切变 | 预测式风切变 | 系统功能 | FCOM | 警告 | Predictive Windshear | 中文版“预测／预测式／预警”并存 | 等义对照 | 中 |
| traffic advisory (ta) | 交通咨询（TA） | 活动咨询 | TCAS 咨询 | FCOM | 警告 | A traffic advisory is generated when … | 中文版警告章节作“活动咨询”（13 次），缩写表作“交通咨询”；采用本 skill 通用译法 | 冲突 | 中 |
| resolution advisory (ra) | 决断咨询（RA） | — | TCAS 咨询 | FCOM | 警告 | RA provides aural warning and guidance | — | 已对齐 | 高 |
| closest approach | 最近接近点 | — | TCAS 几何 | FCOM | 警告 | from the point of closest approach | — | 已对齐 | 高 |
| runway awareness and advisory system (raas) | 跑道识别和咨询系统（RAAS） | 跑道意识和咨询系统 | 系统 | FCOM | 警告 | RAAS | 中文版限制章节与警告章节两种写法；首次保留缩写 | 冲突 | 中 |
| bank angle alert | 坡度角警戒 | — | 警戒 | FCOM | 警告 | Bank Angle Alerts | — | 已对齐 | 高 |
| altitude alerting system | 高度警戒系统 | — | 系统 | FCOM | 警告 | Altitude Alerting System | — | 已对齐 | 高 |
| approach callouts | 进近喊话 | — | 音响提示 | FCOM | 警告 | Approach Callouts | — | 已对齐 | 高 |
| inhibits | 抑制 | — | 系统逻辑 | FCOM | 警告 | Inhibits | 与 silence（静音）区分 | 已对齐 | 高 |

## 高复用句式框架

| English pattern | 中文框架 | 控制点 |
|---|---|---|
| X is opened for A and B operations. | 在 A 和 B 时打开 X。 | — |
| These figures represent approximate amounts of X. | 这些数字表示大致的 X。 | approximate 必须保留；数值不入库 |
| The appropriate X Manual provides additional information on Y. | 相应的 X 手册提供了有关 Y 的更多信息。 | — |
| If a leak develops in X, Y prevents a total system fluid loss. | 如果 X 出现渗漏，Y 会防止系统液压油全部流失。 | total 不能省略 |
| X can be set with either A or B pressurized. | A 或 B 任一有压力时，可以调定 X。 | either 保留“任一” |
| X is set by doing A while simultaneously doing B. | 在 A 的同时 B，即可调定 X。 | 两个动作同时完成，不拆成先后因果 |
| A fault in X may cause Y to illuminate. | X 中的故障可能使 Y 亮。 | may 不译“会” |
| Generally, aurals automatically silence when X no longer exists. | 通常，当 X 不再存在时，音响自动静音。 | Generally 译“通常”，不译“总之” |
| The lights remain illuminated as long as the condition exists. | 只要该情况存在，灯保持亮。 | 持续条件保留 |
| A traffic advisory is generated when the other airplane is approximately N seconds from X. | 当其他飞机距 X 约 N 秒时，产生交通咨询。 | approximately 保留；不补写“必须” |

## 易混边界

- caution 作警告层级标签时按本 skill 规则处理；在 MASTER CAUTION、caution light 等系统语境中译“警戒”。中文版 alert 也作“警戒”，两者并存时需按原文区分。
- silence（静音）、inhibit（抑制）、cutout（切断）是三种不同功能；中文版把 silence 译作“抑制”，与 inhibit 混同。
- 中文版警告章节把 TCAS 的 traffic 统一作“活动”（活动咨询、活动间隔），并在一处把 identifies 译成“必须识别”，增加了情态；译本不沿用。
- proximity switch 是接近电门，与 ground proximity（近地）无关。
- hydraulic leak 的描述中 total／approximately 等程度词必须保留；油量、压力数值不入库。
- 停留刹车的调定方法是两个动作同时进行；中文版语序把结果放在动作中间，翻译时保持原文动作关系。
