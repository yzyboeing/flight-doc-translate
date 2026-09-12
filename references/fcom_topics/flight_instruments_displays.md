# FCOM 场景：飞行仪表与显示

> 来源：同版次中英文 737NG FCOM 本地逐页对照（去身份化）。英文待译原文决定事实；本模块只提供同系统、同文体下的等义措辞。状态和把握度按 `source_authority.md` 的对照状态执行。“首选中文”在“已对齐／等义对照”条目中取自中文版实际用法；“备选中文”可能是行业常见说法，不代表中文版出现过。

## 适用场景

主飞行显示（PFD）与导航显示（ND）的符号、指示、故障旗和信号牌；显示源面板与显示组件转换；EFIS 控制面板；综合备用飞行显示和备用仪表；平视显示（HUD／HGS）；时钟、飞行记录器等。

## 高复用术语与搭配

| English | 首选中文 | 备选中文 | 技术对象 | 文档类型 | 阶段／系统 | 典型搭配 | 使用边界 | 状态 | 把握度 |
|---|---|---|---|---|---|---|---|---|---|
| flight instruments, displays | 飞行仪表、显示 | — | 章节标题 | FCOM | 显示 | chapter title | — | 已对齐 | 高 |
| primary flight display (pfd) | 主飞行显示（PFD） | — | 显示 | FCOM | 显示 | PFD – Airspeed Indications | 首次保留缩写 | 已对齐 | 高 |
| navigation display (nd) | 导航显示（ND） | — | 显示 | FCOM | 显示 | ND Symbology | — | 已对齐 | 高 |
| display electronic unit (deu) | 显示电子组件（DEU） | 电子显示组件 | 电子设备 | FCOM | 显示 | Two DEUs receive data from sensors | 中文版缩写表与正文语序不同；同一译本内统一 | 等义对照 | 中 |
| display units (du) | 显示组件（DU） | — | 显示设备 | FCOM | 显示 | Display Units | unit 统一作“组件” | 已对齐 | 高 |
| displays source panel | 显示源面板 | — | 控制面板 | FCOM | 显示 | DISPLAYS source panel | — | 已对齐 | 高 |
| captain outboard display unit | 机长外侧显示组件 | — | 显示设备 | FCOM | 显示 | Captain Outboard Display Unit | 与内侧显示组件成对 | 已对齐 | 高 |
| upper display unit | 上显示组件 | — | 显示设备 | FCOM | 显示 | UPPER DISPLAY UNIT | 与下显示组件成对 | 已对齐 | 高 |
| display unit failure automatic switching | 显示组件失效自动转换 | — | 系统功能 | FCOM | 显示 | Display Unit Failure Automatic Switching | — | 已对齐 | 高 |
| efis control panel | EFIS 控制面板 | 电子飞行仪表系统控制面板 | 控制面板 | FCOM | 显示 | EFIS Control Panel | 首次可展开缩写 | 已对齐 | 高 |
| display select panel | 显示选择面板 | — | 控制面板 | FCOM | 显示 | Display Select Panel | — | 已对齐 | 高 |
| brightness control | 亮度控制 | — | 控制件 | FCOM | 显示 | Display Brightness Control | — | 已对齐 | 高 |
| failure flag | 故障旗 | 失效旗 | 显示符号 | FCOM | 显示 | Airspeed flag／ILS localizer failure flag | flag 统一作“故障旗” | 已对齐 | 高 |
| airplane symbol | 飞机符号 | — | 显示符号 | FCOM | 显示 | Airplane Symbol | — | 已对齐 | 高 |
| horizon line and pitch scale | 地平线和俯仰刻度 | — | 显示符号 | FCOM | 显示 | Horizon Line and Pitch Scale | — | 已对齐 | 高 |
| bank pointer | 坡度指针 | — | 显示符号 | FCOM | 显示 | Bank Pointer (amber) | 颜色括注照原文 | 已对齐 | 高 |
| slip/skid indication | 内侧滑／外侧滑指示 | 侧／滑指示 | 显示符号 | FCOM | 显示 | Slip/Skid Indication | slip 与 skid 是两种状态；中文版简写作“侧／滑指示”，首次可加英文 | 风格候选 | 中 |
| flight director bar | 飞行指引杆 | — | 显示符号 | FCOM | 显示 | Flight Director Bar (magenta) | — | 已对齐 | 高 |
| flight path vector (fpv) | 飞行航径矢量（FPV） | 飞行航径指引 | 显示符号 | FCOM | 显示 | Flight Path Vector (FPV) Switch | 中文版缩写表作“飞行航径指引”，与“指引杆”易混；采用“矢量” | 冲突 | 中 |
| speed trend vector | 空速趋势矢量 | 空速趋势指引 | 显示符号 | FCOM | 显示 | Speed Trend Vector (green) | 中文版两种写法；vector 统一作“矢量” | 冲突 | 中 |
| current airspeed | 现飞空速 | 当前空速 | 显示数据 | FCOM | 显示 | Current Airspeed (white) | 与 selected speed 分开 | 等义对照 | 中 |
| selected speed | 选择的速度 | 所选速度 | 显示数据 | FCOM | 显示 | Selected Speed (magenta) | 中文版另作“选择的空速”；原文为 speed 时不改成 airspeed | 等义对照 | 中 |
| minimum speed | 最小速度 | — | 显示数据 | FCOM | 显示 | Minimum Speed (red and black) | 与最小机动速度分开 | 已对齐 | 高 |
| landing reference speed | 着陆基准速度 | — | 显示数据 | FCOM | 显示 | Landing Reference Speed (green) | — | 已对齐 | 高 |
| takeoff reference speeds | 起飞基准速度 | — | 显示数据 | FCOM | 显示 | Takeoff Reference Speeds | — | 已对齐 | 高 |
| baro minimums pointer | BARO 最低标准指针 | BARO 最低下降高度指针 | 显示符号 | FCOM | 显示 | BARO Minimums Pointer | minimums 包括 DA／MDA；中文版作“最低下降高度”，范围被缩小 | 冲突 | 中 |
| approach minimums | 进近最低标准 | — | 运行标准 | FCOM | 显示 | Approach Minimums | — | 已对齐 | 高 |
| barometric setting | 气压调定 | 气压设置 | 显示数据 | FCOM | 显示 | Barometric Setting | “调定”用于气压基准 | 已对齐 | 高 |
| baro standard (std) switch | 气压标准（STD）电门 | — | 控制件 | FCOM | 显示 | BARO STD switch (inner) | — | 已对齐 | 高 |
| radio altitude | 无线电高度 | — | 显示数据 | FCOM | 显示 | Radio Altitude Indications | — | 已对齐 | 高 |
| vertical speed indications | 垂直速度指示 | — | 显示 | FCOM | 显示 | PFD – Vertical Speed Indications | — | 已对齐 | 高 |
| heading and track indications | 航向和航迹指示 | — | 显示 | FCOM | 显示 | Heading and Track Indications | heading 与 track 不合并 | 已对齐 | 高 |
| track pointer | 航迹指针 | — | 显示符号 | FCOM | 显示 | Track Pointer (white) | — | 已对齐 | 高 |
| expanded localizer scale | 扩展的航向道刻度 | 扩展航向道刻度 | 显示符号 | FCOM | 显示 | Expanded Localizer Scale | localizer 作“航向道” | 已对齐 | 高 |
| glideslope deviation | 下滑道偏差 | — | 显示数据 | FCOM | 显示 | Glideslope Deviation Line | glideslope 作“下滑道”，与 glide path“下滑航径”分开 | 已对齐 | 高 |
| rising runway | 跑道升起符号 | 升起跑道 | 显示符号 | FCOM | 显示 | Rising Runway (green with magenta stem) | — | 等义对照 | 中 |
| map mode | 地图方式 | — | 显示方式 | FCOM | 显示 | Navigation Displays – MAP Mode | 与计划方式、VOR 方式、进近方式并列 | 已对齐 | 高 |
| plan mode | 计划方式 | — | 显示方式 | FCOM | 显示 | Plan Mode | — | 已对齐 | 高 |
| center map mode | 中心地图方式 | — | 显示方式 | FCOM | 显示 | Expanded and Center MAP Modes | 与扩展地图方式成对 | 已对齐 | 高 |
| range selector | 距离圈选择器 | 范围选择器 | 控制件 | FCOM | 显示 | EFIS Control Panel Range Selector | 中文版两种写法；同一译本内统一 | 等义对照 | 中 |
| navigation advisory messages | 导航咨询信息 | — | 显示信息 | FCOM | 显示 | Navigation Displays – Advisory Messages | advisory 作“咨询” | 已对齐 | 高 |
| vertical situation display (vsd) | 垂直状态显示（VSD） | 垂直情景显示 | 显示 | FCOM | 显示 | Vertical Situation Display | 首次保留缩写 | 已对齐 | 高 |
| offscale | 超出刻度指示 | 超出范围 | 显示信息 | FCOM | 显示 | Offscale (red or amber) | ND 距离外 OFFSCALE 信息中文版另作“超出范围显示” | 等义对照 | 中 |
| integrated standby flight display (isfd) | 综合备用飞行显示（ISFD） | 综合备用飞行仪表 | 备用仪表 | FCOM | 显示 | Integrated Standby Flight Display | 中文版两种写法；display 统一作“显示” | 冲突 | 中 |
| standby magnetic compass | 备用磁罗盘 | — | 备用仪表 | FCOM | 显示 | Standby Magnetic Compass | — | 已对齐 | 高 |
| standby radio magnetic indicator (rmi) | 备用无线电磁指示器（RMI） | — | 备用仪表 | FCOM | 显示 | Standby RMI | — | 已对齐 | 高 |
| head-up display (hud) | 平视显示器（HUD） | — | 显示设备 | FCOM | 显示 | Head-Up Display System | 中文版正文多保留 HUD／HGS 缩写 | 已对齐 | 高 |
| combiner | 组合器 | 合成仪 | HUD 部件 | FCOM | 显示 | Combiner – Lowered | 中文版同一程序中两种写法；同一译本内统一 | 冲突 | 中 |
| stow lever | 收存手柄 | — | 控制件 | FCOM | 显示 | Stow Lever | — | 已对齐 | 高 |
| digital flight data recorder (dfdr) | 数字飞行数据记录仪（DFDR） | 数字飞行数据记录器 | 记录设备 | FCOM | 显示 | Digital Flight Data Recorder | 与 flight recorder（飞行记录器）并存时注意统一“记录器／记录仪” | 已对齐 | 高 |
| aircraft condition monitoring system (acms) | 飞机状态监控系统（ACMS） | — | 系统 | FCOM | 显示 | ACMS | — | 已对齐 | 高 |
| disagree alert | 不一致警戒 | — | 警戒 | FCOM | 显示 | AIRSPEED DISAGREE／ALT DISAGREE／AOA DISAGREE | alert 作“警戒” | 已对齐 | 高 |

## 高复用句式框架

| English pattern | 中文框架 | 控制点 |
|---|---|---|
| The X panel, located on the Y, contains Z. | 位于 Y 上的 X 面板包括 Z。 | 位置信息不省略 |
| During normal operation, with X in AUTO, A supplies data to B while C supplies data to D. | 正常工作时，X 在 AUTO 位，A 向 B 提供数据，同时 C 向 D 提供数据。 | 并行关系保留 |
| If X fails, the remaining X automatically supplies data to all Y. | 如果一部 X 失效，另一部 X 自动向所有 Y 提供数据。 | automatically 保留 |
| A single X failure will continue to supply each pilot with Y. | 单一 X 失效时，仍继续向每位飞行员提供 Y。 | 不写成“不影响” |
| X is shown when Y. | 当 Y 时，显示 X。 | 显示条件不遗漏 |
| X (amber) is displayed when … | X（琥珀色）在……时显示 | 颜色括注照原文，不增加警告等级 |
| For maintenance purposes on the ground, X allows manual selection of Y. | 在地面用于维护目的时，X 允许人工选择 Y。 | 适用条件“地面、维护”不删 |

## 易混边界

- vector、pointer、bar、bug、flag 分别是矢量、指针、杆、游标、故障旗，不互换；中文版对 vector 有“矢量”“指引”两种写法。
- minimums 在显示语境指 BARO 或 RADIO 最低标准，不能一律译成“最低下降高度”。
- glideslope（下滑道，信号）、glide path（下滑航径）、flight path（飞行航径）不能互换。
- 颜色词（white、magenta、amber、green）照原文括注，不据此自行判断警告等级。
- PFD、ND、DEU、DU 等缩写首次出现可展开，之后保留缩写；显示方式名 MAP、PLAN、APP、VOR 可保留英文。
