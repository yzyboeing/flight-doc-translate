# FCOM 场景：电气、发动机与 APU、火警保护

> 来源：同版次中英文 737NG FCOM 本地逐页对照（去身份化）。英文待译原文决定事实；本模块只提供同系统、同文体下的等义措辞。状态和把握度按 `source_authority.md` 的对照状态执行。“首选中文”在“已对齐／等义对照”条目中取自中文版实际用法；“备选中文”可能是行业常见说法，不代表中文版出现过。

## 适用场景

交直流电源系统、汇流条与汇流条连接、备用电源、地面电源；发动机指示、起动与点火、EEC、滑油与燃油、反推；APU 起动和关车、自动卸载；发动机／APU／货舱／盥洗室／轮舱的火警和过热探测与灭火。

## 高复用术语与搭配

| English | 首选中文 | 备选中文 | 技术对象 | 文档类型 | 阶段／系统 | 典型搭配 | 使用边界 | 状态 | 把握度 |
|---|---|---|---|---|---|---|---|---|---|
| ac power system | 交流电源系统 | — | 系统 | FCOM | 电气 | AC Power System | — | 已对齐 | 高 |
| dc power system | 直流电源系统 | — | 系统 | FCOM | 电气 | DC Power System | — | 已对齐 | 高 |
| transfer bus | 转换汇流条 | — | 汇流条 | FCOM | 电气 | AC TRANSFER BUS 1 | bus 统一作“汇流条”，不译“总线” | 已对齐 | 高 |
| main bus | 主汇流条 | — | 汇流条 | FCOM | 电气 | a transfer bus, a main bus | — | 已对齐 | 高 |
| galley bus | 厨房汇流条 | — | 汇流条 | FCOM | 电气 | two galley busses | — | 已对齐 | 高 |
| ground service bus | 地面勤务汇流条 | — | 汇流条 | FCOM | 电气 | ground service bus | — | 已对齐 | 高 |
| ac standby bus | AC 备用汇流条 | 交流备用汇流条 | 汇流条 | FCOM | 电气 | supplies power to the AC standby bus | — | 已对齐 | 高 |
| tie bus | 连接汇流条 | — | 汇流条 | FCOM | 电气 | through the tie bus | — | 已对齐 | 高 |
| bus tie breaker (btb) | 汇流条连接断路器（BTB） | — | 断路器 | FCOM | 电气 | BTB closes automatically | 首次保留缩写 | 已对齐 | 高 |
| generator circuit breaker (gcb) | 发电机线路断路器（GCB） | 发电机断路器 | 断路器 | FCOM | 电气 | closes the related GCB | circuit breaker 在机组面板上是“跳开关”，系统内部断路器译“断路器” | 等义对照 | 中 |
| bus tie system | 汇流条连接系统 | — | 系统 | FCOM | 电气 | Bus Tie System | — | 已对齐 | 高 |
| external power | 外部电源 | 外接电源 | 电源 | FCOM | 电气 | connects external power to both transfer busses | 中文版两种写法（11／8 次）；同一译本内统一 | 冲突 | 中 |
| standby power system | 备用电源系统 | — | 系统 | FCOM | 电气 | Standby Power System | — | 已对齐 | 高 |
| static inverter | 静变流机 | 静态变流器 | 电源设备 | FCOM | 电气 | Static Inverter | — | 已对齐 | 高 |
| transformer rectifier units | 变压整流器 | 变压整流器装置 | 电源设备 | FCOM | 电气 | Transformer Rectifier Units | — | 已对齐 | 高 |
| battery charger | 电瓶充电器 | — | 电源设备 | FCOM | 电气 | Battery Charger Transformer/Rectifier | battery 在机上统一作“电瓶” | 已对齐 | 高 |
| automatic load shedding | 自动卸载 | 自动减载 | 系统功能 | FCOM | 电气 | APU Automatic Load Shedding | — | 已对齐 | 高 |
| generator drive | 发电机驱动 | — | 系统组件 | FCOM | 电气 | Generator Drive and Standby Power Panel | — | 已对齐 | 高 |
| flight deck auxiliary power system | 驾驶舱辅助电源系统 | — | 系统 | FCOM | 电气 | Flight Deck Auxiliary Power System | — | 已对齐 | 高 |
| engine start switches | 发动机起动电门 | — | 控制件 | FCOM | 发动机 | ENGINE START switches | 与起动手柄分开 | 已对齐 | 高 |
| engine start levers | 发动机起动手柄 | — | 控制件 | FCOM | 发动机 | move the engine start lever to IDLE | start lever 译“起动手柄”，与推力手柄分开 | 已对齐 | 高 |
| start valve | 起动活门 | — | 活门 | FCOM | 发动机 | START VALVE OPEN alert | — | 已对齐 | 高 |
| starter cutout speed | 起动机关断速度 | — | 发动机参数 | FCOM | 发动机 | at starter cutout speed | — | 已对齐 | 高 |
| max motoring | 最大带转 | 最大转速率 | 发动机状态 | FCOM | 发动机 | accelerates to the recommended value or max motoring | 中文版作“最大转速率”，与原义（起动机带转稳定转速）有偏差 | 风格候选 | 中 |
| accessory drive gear system | 附件驱动齿轮系统 | — | 传动部件 | FCOM | 发动机 | through the accessory drive gear system | — | 已对齐 | 高 |
| electronic engine control (eec) | 电子发动机控制（EEC） | — | 控制系统 | FCOM | 发动机 | EEC Normal Mode／Alternate Mode | 首次保留缩写 | 已对齐 | 高 |
| eec alternate mode | EEC 备用方式 | — | 工作方式 | FCOM | 发动机 | EEC Alternate Mode | 与正常方式成对 | 已对齐 | 高 |
| abnormal start protection | 非正常起动保护 | — | 系统功能 | FCOM | 发动机 | Abnormal Start Protection (Ground Starts Only) | 括注“仅用于地面起动”不得删除 | 已对齐 | 高 |
| hot start | 热起动 | — | 起动异常 | FCOM | 发动机 | impending hot start | 与湿起动、起动失速分开 | 已对齐 | 高 |
| wet start | 湿起动 | — | 起动异常 | FCOM | 发动机 | a wet start is detected | — | 已对齐 | 高 |
| compressor stall | 压气机失速 | — | 起动异常 | FCOM | 发动机 | compressor stall | 原文另有 engine stall（发动机失速），两者按原文分别译 | 已对齐 | 高 |
| inflight starting | 空中起动 | — | 起动方式 | FCOM | 发动机 | Inflight Starting | — | 已对齐 | 高 |
| primary engine indications | 主发动机指示 | — | 显示 | FCOM | 发动机 | Primary Engine Indications | 与次发动机指示成对 | 已对齐 | 高 |
| secondary engine indications | 次发动机指示 | — | 显示 | FCOM | 发动机 | Secondary Engine Indications | — | 已对齐 | 高 |
| compact display | 密集显示 | 紧凑显示 | 显示格式 | FCOM | 发动机 | Compact Display | — | 已对齐 | 高 |
| n1 redlines | N1 红线 | — | 显示符号 | FCOM | 发动机 | N1 Redlines | — | 已对齐 | 高 |
| n1 command sectors | N1 指令弧线区 | — | 显示符号 | FCOM | 发动机 | N1 Command Sectors | — | 已对齐 | 高 |
| reference n1 bugs | N1 基准游标 | — | 显示符号 | FCOM | 发动机 | Reference N1 Bugs | bug 统一作“游标” | 已对齐 | 高 |
| exhaust gas temperature (egt) start limit redline | 排气温度（EGT）起动限制红线 | — | 显示符号 | FCOM | 发动机 | EGT Start Limit Redlines | — | 已对齐 | 高 |
| amber band | 琥珀色区域 | 琥珀色带 | 显示符号 | FCOM | 发动机 | EGT Amber Bands | 颜色照原文；不自行加警告含义 | 已对齐 | 高 |
| airborne vibration monitoring system | 空中振动监控系统 | 机载振动监控系统 | 系统 | FCOM | 发动机 | Airborne Vibration Monitoring System | — | 已对齐 | 高 |
| thrust reverser | 反推装置 | 反推 | 装置 | FCOM | 发动机 | Thrust Reverser | 中文版多数页面简称“反推”，reverse thrust 也作“反推”；需要区分装置与推力时用“反推装置／反推力” | 等义对照 | 中 |
| reverse thrust levers | 反推手柄 | 反推力手柄 | 控制件 | FCOM | 发动机 | move the reverse thrust levers to the interlocks | 与前推力手柄成对 | 已对齐 | 高 |
| forward thrust levers | 前推（推力）手柄 | 前推力手柄 | 控制件 | FCOM | 发动机 | Verify that the forward thrust levers are closed | 与反推手柄成对；中文 FCOM 作“前推力手柄”，按 SD-5 统一 | 已对齐 | 高 |
| idle operation | 慢车操作 | — | 工作状态 | FCOM | 发动机 | Idle Operation | — | 已对齐 | 高 |
| apu shutdown | APU 关车 | — | 动作 | FCOM | APU | APU Shutdown | — | 已对齐 | 高 |
| apu ground control panel | APU 地面控制面板 | — | 控制面板 | FCOM | APU | APU Ground Control Panel | — | 已对齐 | 高 |
| apu generator off bus (gen off bus) light | APU 发电机断开汇流条（GEN OFF BUS）灯 | — | 指示灯 | FCOM | APU | APU GEN OFF BUS light | 灯名可保留英文标签 | 已对齐 | 高 |
| fire protection | 火警保护 | 防火 | 章节标题 | FCOM | 火警 | Fire Protection | — | 已对齐 | 高 |
| engine overheat and fire detection | 发动机过热和火警探测 | — | 系统功能 | FCOM | 火警 | Engine Overheat and Fire Detection | 过热与火警两个探测对象都保留 | 已对齐 | 高 |
| engine fire switch | 发动机火警电门 | — | 控制件 | FCOM | 火警 | Engine Fire Switch | 拔出／转动动作服从 QRH 用法 | 已对齐 | 高 |
| apu fire control handle | APU 火警控制手柄 | APU 灭火手柄 | 控制件 | FCOM | 火警 | APU FIRE CONTROL handle | 中文版正常程序另作“灭火手柄”；同一译本内统一 | 冲突 | 中 |
| fire switch override | 火警电门超控 | 火警电门操控 | 控制件功能 | FCOM | 火警 | Fire Switch Override | override 统一作“超控”（中文版目录作“操控”） | 等义对照 | 中 |
| bottle discharged light | 灭火瓶释放灯 | — | 指示灯 | FCOM | 火警 | Engine BOTTLE DISCHARGED Light | discharge 作“释放” | 已对齐 | 高 |
| extinguisher test | 灭火瓶测试 | — | 测试 | FCOM | 火警 | Extinguisher Test | — | 已对齐 | 高 |
| fault/inop test | 故障／不工作测试 | — | 测试 | FCOM | 火警 | FAULT/INOP Test Detection | — | 已对齐 | 高 |
| detector inoperative (det inop) light | 探测器不工作（DET INOP）灯 | — | 指示灯 | FCOM | 火警 | APU DET INOP light | — | 已对齐 | 高 |
| fire warning bell cutout switch | 火警警铃切断电门 | — | 控制件 | FCOM | 火警 | BELL CUTOUT | 中文版把 CUTOUT 写作 CUTOFF；标签照原文 | 等义对照 | 中 |
| master fire warning light | 主火警灯 | 主火警警告灯 | 指示灯 | FCOM | 火警 | master FIRE WARN lights | — | 已对齐 | 高 |
| cargo compartment fire suppression | 货舱火情抑制 | 货舱灭火 | 系统功能 | FCOM | 火警 | Cargo Compartment Fire Suppression | suppression 为抑制，不等于扑灭；中文版标题作“货舱灭火”、正文作“火情抑制” | 冲突 | 中 |
| cargo compartment smoke detection | 货舱烟雾探测 | — | 系统功能 | FCOM | 火警 | Cargo Compartment Smoke Detection | — | 已对齐 | 高 |
| lavatory fire protection | 盥洗室火警保护 | — | 系统功能 | FCOM | 火警 | Lavatory Fire Protection | — | 已对齐 | 高 |
| wheel well fire detection | 轮舱火警探测 | — | 系统功能 | FCOM | 火警 | Main Wheel Well Fire Detection | — | 已对齐 | 高 |
| inoperative loop | 不工作的环路 | 失效环路 | 探测回路 | FCOM | 火警 | test with an inoperative loop | — | 等义对照 | 高 |

## 高复用句式框架

| English pattern | 中文框架 | 控制点 |
|---|---|---|
| Each X consists of A, B and C. | 每个 X 由 A、B 和 C 组成。 | 列举项不增减 |
| If the source powering X fails or is disconnected, X can be powered by Y. | 如果向 X 供电的电源失效或被断开，X 可以由 Y 供电。 | can 保持可能性 |
| Whichever source is selected last powers both busses. | 最后选择的电源向两套汇流条供电。 | — |
| It is not possible to X. | 不可能 X。 | 不改成“不得 X” |
| by momentarily positioning the X switch to ON | 将 X 电门瞬间放到 ON 位 | momentarily 不能省略 |
| X requires A and B. | X 需要 A 和 B。 | — |
| When X accelerates to Y, moving Z to IDLE opens A. | 当 X 加速到 Y 时，将 Z 放到 IDLE 位会打开 A。 | 条件与结果顺序保持 |
| Initial X indications lag actual X by approximately N seconds. | 起始 X 指示比实际 X 约晚 N 秒。 | approximately 保留 |
| X may occur before Y. | X 可能出现在 Y 之前。 | may 不译“会” |
| These protection features are not available during X. | 在 X 期间，这些保护功能不起作用。 | 不补写替代措施 |
| X can extinguish, remain illuminated, or re-illuminate. | X 可能熄灭、保持亮或重新亮。 | 三种状态并列保留 |
| The system is designed to suppress, not extinguish, a fire. | 此系统用于抑制火情，而不是灭火。 | suppress 与 extinguish 的对比不能丢 |

## 易混边界

- circuit breaker 在机组面板（P6、P18）上译“跳开关”，在系统描述中的 GCB、BTB 等部件译“断路器”，不混用。
- generator、engine generator、engine-driven generator 在中文版分别作“发电机”“发动机驱动的发电机”；原文未写 driven 时不补。
- fire suppression 与 fire extinguishing 不同：前者是抑制，后者是灭火；中文版标题统一成“灭火”，属于风险较高的简化。
- hot start、wet start、engine stall、compressor stall 是不同的起动异常，不统一成“起动失败”。
- APU 与发动机的 shutdown 均译“关车”；与电气的 power down（断电）区分。
- 中文版把部分 EGT 显示条目放错位置（目录中“发动机振动指示／燃油流量指示”对应错误），目录配对不能作为术语依据。
