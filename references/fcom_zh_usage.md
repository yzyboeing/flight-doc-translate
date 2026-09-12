# FCOM 中文用法路由

本文件是 FCOM（飞行机组操作手册）系统描述、控制和指示、正常／补充程序、限制和性能章节表达的总入口。条目来自同版次中英文 737NG FCOM 的本地逐页对照（英文为制造商为运营人定制的版本，中文为运营人编译版）；源 PDF、页码、版本标识和运营人身份不属于本 skill，也不得随 skill 分发。

## 使用边界

- 英文待译原文始终决定系统名称、动作、条件、逻辑、情态、数字、构型和适用性。本路由与各模块只在对象、系统和文体相同时提供优先中文措辞。
- FCOM 模块负责系统名称、控制件与指示、系统逻辑描述和程序用语；不决定 FCTM 的训练叙述，也不改变 QRH 检查单的步骤、分支和完成语句。检查单项目优先读 [QRH 中文用法路由](qrh_zh_usage.md)。
- 本路由不是运行批准资料，不保存程序步骤、限制值、性能数据、构型有效性或连续正文。不得把短语拼接成原文没有的程序。
- 中英文按页对齐程度高（约 97% 的页面页码标识一致），但中文版内部存在同词多译、少数误译和旧版次页面；因此每条只在逐项核对后才标“已对齐”，其余标“等义对照／风格候选／冲突”。页面对齐不等于逐句对齐。
- 模块表中“首选中文”在“已对齐／等义对照”条目中取自中文版实际用法；“备选中文”可能是行业常见说法，不代表中文版出现过；“风格候选／冲突”条目的首选是按原文校正后的建议，使用前进入确认关口。
- 固定驾驶舱标签、灯名、方式名、CDU 页面名和缩写原则上保留英文；中文动作与英文标签并存时保持识别优先。
- 同一英文词因系统、词性或控制对象改变译法时，按模块中的语境条目处理，禁止无条件全局替换。

## 按内容加载

| 内容或检索线索 | 必读模块 |
|---|---|
| 正常程序、扩展程序、机组职责、面板巡视、补充程序、限制和操作信息 | [程序结构、补充程序与限制](fcom_topics/procedures_limitations.md) |
| 飞机尺寸与面板布局、驾驶舱座椅和照明、舱门、紧急设备和撤离、氧气、空调、引气、增压、设备冷却 | [飞机概况、紧急设备、舱门与气源](fcom_topics/airplane_general_air_systems.md) |
| 探头加温、风挡加温、发动机和机翼防冰、雨刷；AFDS、MCP、自动油门、FMA；音频、内话、VHF／HF、SELCAL | [防冰排雨、自动飞行与通讯](fcom_topics/anti_ice_autoflight_communications.md) |
| 交直流电源、汇流条、备用电源；发动机指示、起动点火、EEC、反推；APU；火警和过热探测、灭火 | [电气、发动机与 APU、火警](fcom_topics/electrical_engines_apu_fire.md) |
| 副翼、升降舵、方向舵、襟翼缝翼、减速板、安定面配平、马赫／速度配平、偏航阻尼器 | [飞行操纵](fcom_topics/flight_controls.md) |
| PFD／ND 符号和故障旗、显示源与 DEU、EFIS 控制面板、备用仪表、HUD | [飞行仪表与显示](fcom_topics/flight_instruments_displays.md) |
| FMC／CDU 术语与页面、飞行阶段、LNAV／VNAV、航路修改、RTA、偏置、IRS、GPS、数据链 | [飞行管理与导航](fcom_topics/flight_management_navigation.md) |
| 燃油、液压、起落架、刹车和防滞、空／地系统、主警告／主警戒、形态警告、GPWS、TCAS、RAAS | [燃油、液压、起落架与警告](fcom_topics/fuel_hydraulics_gear_warnings.md) |
| 性能签派、空中性能的表题和说明句 | [性能签派与空中性能](fcom_topics/performance_dispatch_inflight.md) |

跨系统材料可以加载多个模块，但不要因孤立词命中而加载全部 FCOM 模块。

## 通用动作与状态

以下为实际计数或逐条核对后的通用表达（计数来自对齐页中的控制件—状态行及全文）。

| English | 优先中文 | 使用边界 |
|---|---|---|
| verify | 核实 | 中文版正常／补充程序中“核实”242 次、“证实”208 次混用；本 skill 统一“核实”，“证实”只作运营人风格备选 |
| check | 检查 | 控制件—状态行计数 87 次，稳定 |
| select | 选择 | 计数 56 次，稳定 |
| push | 按压 | 计数 50 次；瞬时动作写 push momentarily“瞬时按下” |
| set | 调定／设置 | 控制件—状态行“设置”38 次、“调定”13 次；速度、高度、推力、气压基准用“调定”，模式或一般参数可用“设置” |
| as needed / as required | 按需 | 不补写判断标准 |
| guard closed | 护盖盖好 | 对象是护盖 |
| illuminated / extinguished | 亮／灭 | extinguish 可作“熄灭”；flicker 译“闪烁”，不写作易与“明亮”混淆的“闪亮” |
| illuminates / remains illuminated | 亮／保持亮 | 状态持续条件不省略 |
| engage / arm / disengage / disconnect | 接通／预位／脱开／断开 | 自动驾驶、自动油门的 disengage 用“脱开” |
| extend / retract | 放出／收上 | 起落架动作可作“放下／收起” |
| positioned to / moved to | 放在……位／移至……位 | 目标位置保留英文标签 |
| momentarily | 瞬间／瞬时 | 不能省略 |
| controls and indicators | 控制和指示 | 章节标题用语 |
| system description | 系统描述 | 章节标题用语 |
| schematic | 示意图 | 图题用语 |
| introduction | 介绍 | 章节标题用语 |

## 系统描述句式框架

这些是翻译框架，不是可脱离原文使用的系统说明。

| English pattern | 中文框架 | 控制点 |
|---|---|---|
| X provides Y to Z | X 向 Z 提供 Y | 主体和对象不颠倒 |
| X is controlled by Y | X 由 Y 控制 | 与 powered by（供电）、operated by（驱动）区分 |
| X is powered by Y | X 由 Y 供电／供压 | 电源用“供电”，液压用“供压” |
| with A in B, X | 当 A 在 B 位时，X | 条件放在句首 |
| if X fails, Y automatically Z | 如果 X 失效，Y 自动 Z | automatically 保留 |
| X is inhibited when Y | Y 时 X 被抑制 | inhibit 与 silence 分开 |
| X may Y | X 可能 Y | 不写成“会” |
| X cannot be Y | 不能 Y X | 能力限制，不改成“禁止” |
| X is prohibited | 禁止 X | 保留禁止强度 |
| Refer to Chapter N, X | 参见第 N 章 X | 交叉引用照原文 |
| X (amber/white/green) | X（琥珀色／白色／绿色） | 颜色照原文，不据此改警告等级 |

## 与其他文体的已知冲突

- `traffic advisory`：本 skill 通用“交通咨询”；FCOM 中文版警告章节作“活动咨询”，缩写表作“交通咨询”。默认“交通咨询”，见 [术语冲突与决策边界](terminology_conflicts.md)。
- `missed approach`：FCTM 用法作“复飞”；FCOM 中文版程序标题“Go-Around and Missed Approach Procedure”作“复飞和中断进近程序”。标题中两词并列时须保留两个不同中文，默认沿用 FCTM 规则并把“中断进近”作为等义候选。
- `engine inoperative`：叙述中作“发动机不工作”；性能章节标题与 All Engines 成对时作“单发”。
- `CAUTION` 标签：本 skill 作“注意”；FCOM 中文版多保留英文 CAUTION:，少数作“警戒：”，而“警戒”在该手册中同时用于 caution light 和 alert。译本不照搬中文版标签。
- `as applicable`：应作“如适用”；中文版多处误作“如可用”。

## 中文版已证实的误用（不得沿用）

以下只记录去身份化的误用类型，用于提醒逐条核对，不作为对中文版的全面评价：

- 主语或对象改变：some aviation weather vendors 被译成“有些气象雷达”；ADIRU 提供的马赫信息被译成“大气数据计算机”；ramp 被译成“跑道”。
- 情态被加强或加入：can only 被译成“必须”；TCAS identifies 被译成“必须识别”；Caution should be exercised 被译成“要特别注意”。
- 术语错置：breakaway thrust 被译成“起飞推力”并补写“不足”；redundant 被译成“充裕”；Generally 被译成“总之”；headphone 被译成“吊杆式话筒”。
- 版次落后：少数页面的中文页脚日期早于英文页，对应内容可能来自旧版次；这类页面的条目只作风格候选。

## 每次使用前核对

1. 待译材料是否为 FCOM 系统描述／控制和指示／程序／限制文体，还是 QRH 检查单或 FCTM 训练叙述；
2. 条目的系统、控制对象和目标状态是否与当前句一致；
3. 译法是否改变情态、条件、否定、范围或主体；
4. 标为“冲突”的条目是否已在初始方案或终稿前确认中提出，同一译本内是否统一；
5. 是否误把固定标签、CDU 页面名译成中文而影响辨识。
