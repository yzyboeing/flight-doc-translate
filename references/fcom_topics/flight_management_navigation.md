# FCOM 场景：飞行管理与导航

> 来源：同版次中英文 737NG FCOM 本地逐页对照（去身份化）。英文待译原文决定事实；本模块只提供同系统、同文体下的等义措辞。状态和把握度按 `source_authority.md` 的对照状态执行。“首选中文”在“已对齐／等义对照”条目中取自中文版实际用法；“备选中文”可能是行业常见说法，不代表中文版出现过。

## 适用场景

飞行管理计算机（FMC）与控制显示组件（CDU）的术语、页面、提示和信息；飞行阶段划分；LNAV／VNAV、航路和航段修改、等待、RTA、偏置；惯性基准系统（IRS）、GPS、无线电导航、ATC 数据链和应答机。页面标题与行标签多保留英文。

## 高复用术语与搭配

| English | 首选中文 | 备选中文 | 技术对象 | 文档类型 | 阶段／系统 | 典型搭配 | 使用边界 | 状态 | 把握度 |
|---|---|---|---|---|---|---|---|---|---|
| flight management, navigation | 飞行管理、导航 | — | 章节标题 | FCOM | FMS | chapter title | — | 已对齐 | 高 |
| flight management computer (fmc) | 飞行管理计算机（FMC） | — | 计算机 | FCOM | FMS | FMC | 首次保留缩写 | 已对齐 | 高 |
| control display unit (cdu) | 控制显示组件（CDU） | — | 控制显示设备 | FCOM | FMS | CDU | — | 已对齐 | 高 |
| multi-purpose control and display unit (mcdu) | 多功能控制和显示组件（MCDU） | — | 控制显示设备 | FCOM | FMS | MCDU | — | 已对齐 | 高 |
| line select keys | 行选键 | — | 控制件 | FCOM | FMS | push the line select key | — | 已对齐 | 高 |
| scratchpad | 草稿栏 | — | CDU 区域 | FCOM | FMS | scratchpad message | 中文版统一作“草稿栏”（实际计数 126 次） | 已对齐 | 高 |
| prompt | 提示 | — | CDU 元素 | FCOM | FMS | ACTIVATE prompt | 中文版 FMC 术语表定义项 | 已对齐 | 高 |
| active | 生效的 | 现用 | 数据状态 | FCOM | FMS | active flight plan data | 与 inactive（未生效）成对 | 已对齐 | 高 |
| inactive | 未生效 | — | 数据状态 | FCOM | FMS | inactive route | — | 已对齐 | 高 |
| activate | 生效 | 激活 | CDU 动作 | FCOM | FMS | push the ACTIVATE prompt | 动作与状态同字，结合“按压 ACTIVATE 提示”语境 | 等义对照 | 中 |
| execute | 执行 | — | CDU 动作 | FCOM | FMS | push the EXEC key | — | 已对齐 | 高 |
| erase | 清除 | 抹除 | CDU 动作 | FCOM | FMS | ERASE prompt | 中文版另作“擦除／抹除”；与 delete 区分 | 等义对照 | 中 |
| delete | 删除 | — | CDU 动作 | FCOM | FMS | DELETE key | — | 已对齐 | 高 |
| modify | 修改 | — | CDU 状态 | FCOM | FMS | MOD page title | — | 已对齐 | 高 |
| initialize | 初始化 | 起始 | CDU 动作 | FCOM | FMS | initialize the FMC | 页面名 POS INIT／PERF INIT 中文版作“位置起始／性能起始” | 等义对照 | 中 |
| econ | 经济 | — | 速度方式 | FCOM | FMS | ECON speed | — | 已对齐 | 高 |
| altitude restriction | 高度限制 | — | 航路约束 | FCOM | FMS | altitude restriction at a waypoint | 与 speed restriction 成对；constraint 另见“限制” | 已对齐 | 高 |
| speed restriction | 速度限制 | — | 航路约束 | FCOM | FMS | speed restriction | — | 已对齐 | 高 |
| waypoint | 航路点 | — | 导航点 | FCOM | FMS | Next Waypoint | — | 已对齐 | 高 |
| active waypoint | 现飞航路点 | 生效航路点 | 导航点 | FCOM | FMS | Active Waypoint | 中文版两种写法（“现飞”“生效”）；同一译本内统一 | 冲突 | 中 |
| route discontinuity | 航路不连续 | — | 航路状态 | FCOM | FMS | ROUTE DISCONTINUITY | — | 已对齐 | 高 |
| leg | 航段 | — | 航路结构 | FCOM | FMS | RTE LEGS page | — | 已对齐 | 高 |
| takeoff phase | 起飞阶段 | — | 飞行阶段 | FCOM | FMS | The takeoff phase begins with … | — | 已对齐 | 高 |
| thrust reduction altitude | 减推力高度 | — | 高度 | FCOM | FMS | extends to the thrust reduction altitude | — | 已对齐 | 高 |
| top of climb (t/c) | 爬升顶点（T/C） | — | 航路点 | FCOM | FMS | T/C point | — | 已对齐 | 高 |
| top of descent (t/d) | 下降顶点（T/D） | — | 航路点 | FCOM | FMS | T/D point | — | 已对齐 | 高 |
| end of descent (e/d) | 下降终点（E/D） | — | 航路点 | FCOM | FMS | E/D ALT | — | 已对齐 | 高 |
| step climb | 梯度爬升 | 阶梯爬升 | 垂直剖面 | FCOM | FMS | cruise can include step climbs | — | 已对齐 | 高 |
| en route descent | 航路下降 | — | 垂直剖面 | FCOM | FMS | step climbs and en route descents | — | 已对齐 | 高 |
| flight complete | 飞行完成 | — | 飞行阶段 | FCOM | FMS | flight complete phase | — | 已对齐 | 高 |
| cost index | 成本指数 | — | 性能参数 | FCOM | FMS | COST INDEX | — | 已对齐 | 高 |
| gross weight (gw) | 全重（GW） | 总重 | 重量 | FCOM | FMS | GW | — | 已对齐 | 高 |
| present position (ppos) | 现在位置（PPOS） | 当前位置 | 位置 | FCOM | FMS | PPOS | — | 已对齐 | 高 |
| position shift | 位置偏移 | 位置漂移 | 导航数据 | FCOM | FMS | Position Shift page | shift 是偏移，不是 drift；中文版作“位置漂移” | 冲突 | 中 |
| crosstrack error (xtk error) | 横向航迹偏差（XTK ERROR） | 偏航距 | 导航数据 | FCOM | FMS | XTK ERROR | 常用简称“偏航距”；与航迹角误差分开 | 已对齐 | 高 |
| lateral offset | 水平偏置 | 横向偏置 | 航路修改 | FCOM | FMS | Lateral Offset | offset 作“偏置”，不作“偏离” | 已对齐 | 高 |
| offset (ofst) light | 偏置（OFST）灯 | 偏离灯 | 指示灯 | FCOM | FMS | OFST light illuminated | 中文版作“偏离灯”，与 lateral offset 不一致 | 冲突 | 中 |
| direct to | 直飞 | — | 航路修改 | FCOM | FMS | Direct To and Intercept Course | — | 已对齐 | 高 |
| intercept course | 切入航道 | — | 航路修改 | FCOM | FMS | INTC CRS | — | 已对齐 | 高 |
| hold at | 在……等待 | — | 等待 | FCOM | FMS | HOLD AT waypoint | 保留等待定位点 | 已对齐 | 高 |
| required time of arrival (rta) | 所需到达时间（RTA） | 要求到达时间 | 时间约束 | FCOM | FMS | RTA | 中文版两种写法；同一译本内统一 | 冲突 | 中 |
| reduced climb | 减推力爬升 | — | 推力方式 | FCOM | FMS | CLB-1 and CLB-2 | 与减功率爬升（derated thrust climb）分开 | 已对齐 | 高 |
| derated thrust climb | 减功率爬升 | — | 推力方式 | FCOM | FMS | Derated Thrust Climb | derate 作“减功率” | 已对齐 | 高 |
| engine out climb | 单发爬升 | — | 飞行阶段 | FCOM | FMS | ENG OUT CLB | FMC 页面名语境；叙述中 engine inoperative 仍作“发动机不工作” | 已对齐 | 高 |
| optimum/maximum altitude (opt/max) | 最佳／最大高度（OPT/MAX） | — | 性能数据 | FCOM | FMS | OPT/MAX | — | 已对齐 | 高 |
| early descent | 提前下降 | — | 垂直剖面 | FCOM | FMS | Early Descent | — | 已对齐 | 高 |
| inertial reference system (irs) | 惯性基准系统（IRS） | — | 系统 | FCOM | 导航 | IRS Mode Selector | — | 已对齐 | 高 |
| irs alignment | IRS 校准 | IRS 对准 | 系统动作 | FCOM | 导航 | IRS alignment | 中文版作“校准”；同一译本内统一 | 等义对照 | 中 |
| global positioning system (gps) | 全球定位系统（GPS） | — | 系统 | FCOM | 导航 | GPS Position L/R | — | 已对齐 | 高 |
| radio navigation systems | 无线电导航系统 | — | 系统 | FCOM | 导航 | Radio Navigation Systems | — | 已对齐 | 高 |
| marker beacon | 指点标 | — | 导航设备 | FCOM | 导航 | Marker Beacon Annunciations | — | 已对齐 | 高 |
| navaid | 助航设备 | 导航台 | 导航设备 | FCOM | 导航 | Navaid Identifier Decoding | — | 已对齐 | 高 |
| identifier | 识别码 | 代码 | 导航数据 | FCOM | 导航 | navaid identifier | — | 已对齐 | 高 |
| air traffic control (atc) transponder | 空中交通管制（ATC）应答机 | — | 设备 | FCOM | 导航 | ATC Transponder | — | 已对齐 | 高 |
| data link | 数据链 | — | 通讯方式 | FCOM | 导航 | ATC Data Link | — | 已对齐 | 高 |
| uplink | 上行数据链 | 上链 | 数据方向 | FCOM | 导航 | FMC Data Link Uplinks | 与 downlink（下行数据链）成对 | 等义对照 | 中 |
| free text | 自由文本 | — | 报文字段 | FCOM | 导航 | FREE TEXT | — | 已对齐 | 高 |

## 高复用句式框架

| English pattern | 中文框架 | 控制点 |
|---|---|---|
| The X phase begins with Y and extends to Z. | X 阶段从 Y 开始，延续到 Z。 | 起止点均保留 |
| X is where the airplane reaches Y. | X 指飞机到达 Y 的位置。 | 定义句不扩写 |
| X can include A and B. | X 可包括 A 和 B。 | can 保持可能性 |
| Push – • moves data from A to B • selects C as applicable | 按压——• 将数据从 A 移至 B • 按适用情况选择 C | as applicable 译“按适用情况” |
| Illuminated (white) – X is shown. | 亮（白色）——显示 X。 | 颜色照原文 |
| Illuminated (amber) for test purposes only. | 仅在测试时亮（琥珀色）。 | only 的范围不扩大 |
| X will not illuminate for Y. | Y 时 X 不会亮。 | 否定对象不变 |
| A subsystem other than X is requesting control of Y. | X 以外的子系统正在请求控制 Y。 | — |
| To make an inactive route active requires two steps: • A • then B | 把未生效航路变成生效航路需要两个步骤：• A • 然后 B | 步骤数和顺序不变 |

## 易混边界

- CDU 页面标题、提示和按键名（RTE LEGS、EXEC、ACTIVATE 等）原则上保留英文；中文只用于叙述或首次括注。
- active 在 FMC 语境中作“生效的”，与 active waypoint“现飞航路点”不同；中文版两种写法并存。
- erase（撤销未执行的修改）、delete（DELETE 键删除数据）、clear（CLR 键清除草稿栏）是三种操作；中文版 erase 与 CLR 均作“清除”，同一段并存时 erase 可作“抹除”以示区分。
- offset 统一作“偏置”；position shift 是“位置偏移”，不是“漂移”。
- reduced climb（减推力爬升）与 derated thrust climb（减功率爬升）不能统一成“减推力”。
- initialize 在页面名 POS INIT／PERF INIT 中被中文版作“起始”，在动词语境作“初始化”；同一译本内按语境统一。
