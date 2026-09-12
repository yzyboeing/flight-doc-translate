# FCOM 场景：防冰排雨、自动飞行与通讯

> 来源：同版次中英文 737NG FCOM 本地逐页对照（去身份化）。英文待译原文决定事实；本模块只提供同系统、同文体下的等义措辞。状态和把握度按 `source_authority.md` 的对照状态执行。“首选中文”在“已对齐／等义对照”条目中取自中文版实际用法；“备选中文”可能是行业常见说法，不代表中文版出现过。

## 适用场景

探头和传感器加温、风挡加温、发动机与机翼防冰、风挡雨刷；自动驾驶飞行指引系统（AFDS）、方式控制面板（MCP）、自动油门、方式信号牌、指令速度限制和恢复方式；音频控制面板、内话、甚高频／高频通信、选择呼叫、驾驶舱语音记录器和数据链打印等。

## 高复用术语与搭配

| English | 首选中文 | 备选中文 | 技术对象 | 文档类型 | 阶段／系统 | 典型搭配 | 使用边界 | 状态 | 把握度 |
|---|---|---|---|---|---|---|---|---|---|
| anti-ice, rain | 防冰、排雨 | — | 章节标题 | FCOM | 防冰 | chapter title | — | 已对齐 | 高 |
| probe and sensor heat | 探头和传感器加温 | — | 系统 | FCOM | 防冰 | Probe and Sensor Heat | — | 已对齐 | 高 |
| electrically heated | 电加温 | 电加热 | 工作方式 | FCOM | 防冰 | X are electrically heated | 中文版“加温”为主；不与“加热器”混用 | 已对齐 | 高 |
| alpha vane | 迎角叶片 | 迎角传感器 | 传感部件 | FCOM | 防冰 | alpha vanes are electrically heated | angle of attack vane 在自动飞行章节被译作“迎角传感器”；同一译本内统一 | 等义对照 | 中 |
| static port | 静压孔 | 静压口 | 传感部件 | FCOM | 防冰 | static ports are not heated | — | 已对齐 | 高 |
| engine anti-ice system | 发动机防冰系统 | — | 系统 | FCOM | 防冰 | Engine Anti–Ice System | — | 已对齐 | 高 |
| wing anti-ice system | 机翼防冰系统 | — | 系统 | FCOM | 防冰 | Wing Anti–Ice System | — | 已对齐 | 高 |
| cowl lip | 整流罩前缘 | 整流罩唇口 | 机体部位 | FCOM | 防冰 | cowl lip anti-icing | — | 已对齐 | 高 |
| cowl anti-ice valve | 整流罩防冰活门 | — | 活门 | FCOM | 防冰 | each cowl anti-ice valve | — | 已对齐 | 高 |
| thermal anti-ice (tai) | 热防冰（TAI） | — | 系统功能 | FCOM | 防冰 | Thermal Anti–Ice Indication | 首次保留缩写 | 已对齐 | 高 |
| stall warning logic | 失速警告逻辑 | — | 系统功能 | FCOM | 防冰 | sets stall warning logic for icing conditions | — | 已对齐 | 高 |
| minimum maneuver speed bars | 最小机动速度带 | — | 显示符号 | FCOM | 防冰 | minimum maneuver speed bars on the airspeed indicator | — | 已对齐 | 高 |
| window heat | 风挡加温 | 窗加温 | 系统 | FCOM | 风挡加温 | WINDOW HEAT switches | 面板标签 WINDOW HEAT 可保留英文 | 已对齐 | 高 |
| windshield wipers | 风挡雨刷 | — | 系统 | FCOM | 排雨 | Windshield Wipers | — | 已对齐 | 高 |
| spring-loaded to neutral | 弹簧保持在中立位 | 弹簧加载回中立位 | 控制件特性 | FCOM | 通用 | (spring-loaded to neutral) | 保留回位特性 | 等义对照 | 中 |
| automatic flight | 自动飞行 | — | 章节标题 | FCOM | 自动飞行 | chapter title | — | 已对齐 | 高 |
| autopilot flight director system (afds) | 自动驾驶飞行指引仪系统（AFDS） | 自动驾驶飞行指引系统 | 系统 | FCOM | 自动飞行 | AFDS | 中文版“指引仪系统／指引系统”并存；同一译本内统一 | 冲突 | 中 |
| mode control panel (mcp) | 方式控制面板（MCP） | — | 控制面板 | FCOM | 自动飞行 | MCP | mode 在本手册统一作“方式” | 已对齐 | 高 |
| flight mode annunciations (fma) | 飞行方式信号牌（FMA） | — | 显示 | FCOM | 自动飞行 | Flight Mode Annunciations | 首次保留缩写 | 已对齐 | 高 |
| autothrottle (a/t) | 自动油门（A/T） | — | 系统 | FCOM | 自动飞行 | Autothrottle ARM Switch | — | 已对齐 | 高 |
| autopilot engagement criteria | 自动驾驶接通准则 | — | 条件 | FCOM | 自动飞行 | Autopilot Engagement Criteria | “接通”对应 engage | 已对齐 | 高 |
| autopilot disengagement | 自动驾驶脱开 | — | 动作／状态 | FCOM | 自动飞行 | Autopilot Disengagement | disengage 译“脱开”，不译“断开” | 已对齐 | 高 |
| control wheel steering (cws) | 驾驶盘操纵（CWS） | 驾驶盘操控 | 工作方式 | FCOM | 自动飞行 | Control Wheel Steering Engage Switch | 中文版“操纵／操控”并存；同一译本内统一 | 等义对照 | 中 |
| roll armed mode | 横滚预位方式 | — | 方式状态 | FCOM | 自动飞行 | Roll Armed Mode | armed 译“预位”，与“接通”分开 | 已对齐 | 高 |
| pitch engaged mode | 俯仰接通方式 | — | 方式状态 | FCOM | 自动飞行 | Pitch Engaged Mode | 与预位方式分开 | 已对齐 | 高 |
| level change (lvl chg) | 高度层改变（LVL CHG） | — | 方式 | FCOM | 自动飞行 | Level Change Switch | 方式名首次保留缩写 | 已对齐 | 高 |
| speed intervention (spd intv) | 速度干预（SPD INTV） | — | 方式功能 | FCOM | 自动飞行 | Speed Intervention Switch | — | 已对齐 | 高 |
| altitude intervention (alt intv) | 高度干预（ALT INTV） | — | 方式功能 | FCOM | 自动飞行 | ALT INTV switch | — | 已对齐 | 高 |
| vertical speed thumbwheel | 垂直速度拇指轮 | V/S 指轮 | 控制件 | FCOM | 自动飞行 | Vertical Speed Thumbwheel | 中文版“拇指轮／指轮”并存 | 等义对照 | 中 |
| command speed limiting | 指令速度限制 | — | 系统功能 | FCOM | 自动飞行 | Command Speed Limiting | — | 已对齐 | 高 |
| reversion modes | 恢复方式 | 转换方式 | 系统功能 | FCOM | 自动飞行 | Reversion Modes | 标题作“恢复方式”，正文 revert to 作“转换到”；二者指同一功能 | 冲突 | 中 |
| placard limit | 标牌限制 | — | 速度限制 | FCOM | 自动飞行 | placard limit reversion | — | 已对齐 | 高 |
| underspeed limiting symbol | 低速限制符号 | — | 显示符号 | FCOM | 自动飞行 | overspeed or underspeed limiting symbol | 与超速限制符号成对 | 已对齐 | 高 |
| takeoff/go-around (to/ga) switches | 起飞／复飞（TO/GA）电门 | — | 控制件 | FCOM | 自动飞行 | TO/GA switches | — | 已对齐 | 高 |
| afs operation in windshear | AFS 在风切变中的使用 | 自动飞行系统在风切变中的工作 | 章节标题 | FCOM | 自动飞行 | AFS Operation in Windshear | operation 在此指工作表现，不是机组操作 | 等义对照 | 中 |
| communications | 通讯 | 通信 | 章节标题 | FCOM | 通讯 | chapter title | 中文版“通讯／通信”并存；同一译本内统一 | 等义对照 | 中 |
| audio control panel (acp) | 音频控制面板（ACP） | — | 控制面板 | FCOM | 通讯 | ACP | — | 已对齐 | 高 |
| flight interphone system | 飞行内话系统 | — | 系统 | FCOM | 通讯 | Flight Interphone System | 与勤务内话分开 | 已对齐 | 高 |
| service interphone system | 勤务内话系统 | — | 系统 | FCOM | 通讯 | Service Interphone System | — | 已对齐 | 高 |
| passenger address system | 旅客广播系统 | — | 系统 | FCOM | 通讯 | Passenger Address System | — | 已对齐 | 高 |
| selective calling (selcal) | 选择呼叫（SELCAL） | — | 系统 | FCOM | 通讯 | SELCAL Panel | — | 已对齐 | 高 |
| radio tuning panel | 无线电调谐面板 | — | 控制面板 | FCOM | 通讯 | Radio Tuning Panel | — | 已对齐 | 高 |
| offside tuning light | 另一侧的调谐灯 | — | 指示灯 | FCOM | 通讯 | Offside Tuning Light | — | 已对齐 | 高 |
| frequency transfer switch | 频率转换电门 | — | 控制件 | FCOM | 通讯 | Frequency Transfer Switch | — | 已对齐 | 高 |
| boom microphone | 吊杆式麦克风 | 吊杆话筒 | 通讯设备 | FCOM | 通讯 | hand microphones and boom microphones | microphone 中文版“话筒／麦克风”并存（45／41 次）；同一译本内统一 | 冲突 | 中 |
| push-to-talk (ptt) switch | 按压发话（PTT）电门 | — | 控制件 | FCOM | 通讯 | PTT switch | — | 已对齐 | 高 |
| speakers and headsets | 扬声器和耳机 | — | 通讯设备 | FCOM | 通讯 | Speakers and Headsets | — | 已对齐 | 高 |
| muted | 静音 | — | 设备状态 | FCOM | 通讯 | speakers are muted for PTT operation | — | 已对齐 | 高 |
| cockpit voice recorder | 驾驶舱语音记录器 | — | 记录设备 | FCOM | 通讯 | Cockpit Voice Recorder | — | 已对齐 | 高 |
| degraded audio system operation | 音频系统降级操作 | — | 工作状态 | FCOM | 通讯 | Degraded Audio System Operation | degraded 译“降级” | 已对齐 | 高 |

## 高复用句式框架

| English pattern | 中文框架 | 控制点 |
|---|---|---|
| X is electrically controlled and pressure actuated. | X 由电控制，由压力驱动。 | 控制与驱动分开保留 |
| Positioning the X switch to ON: • allows A • sets B | 将 X 电门放在 ON 位：• 使 A • 调定 B | 冒号后并列结果完整保留 |
| If X fails to move to the position indicated by the Y switch, Z. | 如果 X 不能移至 Y 电门所示的位置，Z。 | “所示位置”不改成“所需位置” |
| X returns to normal when Y if Z has not been used. | 如果未使用过 Z，当 Y 时 X 恢复正常。 | 条件嵌套不能丢 |
| Speeds greater than X cannot be selected from the MCP. | 不能在 MCP 上选择大于 X 的速度。 | 能力限制，不写成禁止 |
| X is based on Y and is approximately Z. | X 根据 Y 确定，约为 Z。 | approximately 必须保留 |
| If this occurs, X modes automatically revert to Y. | 如果发生这种情况，X 方式自动转换到 Y。 | revert to 作“转换到” |
| Either A or B, whichever is engaged in a speed mode, attempts to hold X. | A 或 B 中处于速度方式的那一个试图保持 X。 | attempts to 不译成“保持住” |
| X must be selected to remove Y. | 必须选择 X 才能消除 Y。 | must 保留 |
| The speakers always operate during X. | 在 X 期间，扬声器始终工作。 | 中文版作“始终可用”，operate 应保留“工作” |
| X does not affect the operation of Y. | X 不影响 Y 的工作。 | — |

## 易混边界

- engage／arm／disengage／disconnect 分别为接通／预位／脱开／断开，不互换；自动驾驶和自动油门的 disengage 统一作“脱开”。
- reversion 在标题中被中文版译作“恢复方式”，正文 revert to 译作“转换到”；二者是同一功能，同一译本内选定一种并注明对应。
- TCAS 的 traffic 在中文版警告系统章节多作“活动”，与本 skill 的“交通咨询”冲突，见路由文件。
- “可在地面和空中使用”这类 may be operated 句式保持可能性，不写成“应在地面和空中使用”。
- headphone 是耳机，不得译成“吊杆式话筒”（中文版一处误译）；boom microphone 才是吊杆式麦克风／话筒。
- 探头加温的“not heated”是事实陈述，不能扩写成“不需要加温”。
