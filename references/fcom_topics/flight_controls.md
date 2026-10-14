# FCOM 场景：飞行操纵

> 来源：同版次中英文 737NG FCOM 本地逐页对照（去身份化）。英文待译原文决定事实；本模块只提供同系统、同文体下的等义措辞。状态和把握度按 `source_authority.md` 的对照状态执行。“首选中文”在“已对齐／等义对照”条目中取自中文版实际用法；“备选中文”可能是行业常见说法，不代表中文版出现过。

## 适用场景

主飞行操纵（副翼、升降舵、方向舵）与次级飞行操纵（后缘襟翼、前缘襟翼和缝翼、减速板）、安定面与配平、马赫配平和速度配平、偏航阻尼器、备用方向舵、襟翼卸载、自动缝翼、不对称和偏斜保护。

## 高复用术语与搭配

| English | 首选中文 | 备选中文 | 技术对象 | 文档类型 | 阶段／系统 | 典型搭配 | 使用边界 | 状态 | 把握度 |
|---|---|---|---|---|---|---|---|---|---|
| flight controls | 飞行操纵 | — | 章节标题 | FCOM | 飞行操纵 | chapter title | — | 已对齐 | 高 |
| primary flight control system | 主飞行操纵系统 | — | 系统 | FCOM | 飞行操纵 | The primary flight control system uses … | 与次级飞行操纵分开 | 已对齐 | 高 |
| primary flight control surfaces | 主飞行操纵面 | — | 操纵面 | FCOM | 飞行操纵 | ailerons, elevators and rudder | — | 已对齐 | 高 |
| secondary flight controls | 次级飞行操纵 | 辅助飞行操纵 | 操纵面 | FCOM | 飞行操纵 | high lift devices and speed brakes | — | 已对齐 | 高 |
| high lift devices | 增升装置 | 高升力装置 | 操纵面 | FCOM | 飞行操纵 | high lift devices consisting of … | — | 已对齐 | 高 |
| leading edge devices | 前缘装置 | — | 操纵面 | FCOM | 飞行操纵 | LE devices | 包括前缘襟翼和缝翼 | 已对齐 | 高 |
| trailing edge flaps | 后缘襟翼 | — | 操纵面 | FCOM | 飞行操纵 | TE flaps | — | 已对齐 | 高 |
| flight spoilers | 飞行扰流板 | — | 操纵面 | FCOM | 飞行操纵 | only the flight spoilers extend in the air | 与地面扰流板分开 | 已对齐 | 高 |
| ground spoilers | 地面扰流板 | — | 操纵面 | FCOM | 飞行操纵 | Hydraulic system A powers all ground spoilers | — | 已对齐 | 高 |
| speed brakes | 减速板 | — | 操纵功能 | FCOM | 飞行操纵 | The speed brakes consist of flight spoilers and ground spoilers | speed brake 是功能／手柄，spoiler 是舵面 | 已对齐 | 高 |
| speed brake lever | 减速板手柄 | — | 控制件 | FCOM | 飞行操纵 | SPEED BRAKE lever | — | 已对齐 | 高 |
| flight detent | 飞行卡位 | — | 手柄位置 | FCOM | 飞行操纵 | beyond the FLIGHT DETENT | 与 DOWN 卡位、UP 位分开 | 已对齐 | 高 |
| power control unit (pcu) | 动力控制组件（PCU） | 液压控制组件 | 作动部件 | FCOM | 飞行操纵 | hydraulic power control units | 中文版缩写表作“动力控制组件”，系统描述作“液压控制组件” | 冲突 | 中 |
| control wheel | 驾驶盘 | — | 控制件 | FCOM | 飞行操纵 | control wheel, column and pedals | 与驾驶杆分开 | 已对齐 | 高 |
| control column | 驾驶杆 | — | 控制件 | FCOM | 飞行操纵 | each control column vibrates | — | 已对齐 | 高 |
| rudder pedals | 方向舵脚蹬 | — | 控制件 | FCOM | 飞行操纵 | two pairs of rudder pedals | 与刹车脚蹬区分（SD-5） | 已对齐 | 高 |
| transfer mechanism | 转换机构 | — | 机械部件 | FCOM | 飞行操纵 | allows the pilots to bypass a jammed control | — | 已对齐 | 高 |
| jammed control | 卡阻的操纵 | 操纵卡阻 | 故障状态 | FCOM | 飞行操纵 | bypass a jammed control or surface | — | 已对齐 | 高 |
| aileron trim switches | 副翼配平电门 | — | 控制件 | FCOM | 飞行操纵 | aileron trim switches | — | 已对齐 | 高 |
| rudder trim control | 方向舵配平控制 | — | 控制件 | FCOM | 飞行操纵 | rudder trim control | — | 已对齐 | 高 |
| stabilizer | 安定面 | 水平安定面 | 操纵面 | FCOM | 飞行操纵 | The horizontal stabilizer is positioned by … | — | 已对齐 | 高 |
| stabilizer trim switches | 安定面配平电门 | — | 控制件 | FCOM | 飞行操纵 | stab trim switches on the control wheel | — | 已对齐 | 高 |
| stabilizer trim cutout switches | 安定面配平切断电门 | — | 控制件 | FCOM | 飞行操纵 | STAB TRIM cutout switches | — | 已对齐 | 高 |
| stabilizer trim override switch | 安定面配平超控电门 | — | 控制件 | FCOM | 飞行操纵 | in the OVERRIDE position | — | 已对齐 | 高 |
| stabilizer trim wheel | 安定面配平轮 | — | 控制件 | FCOM | 飞行操纵 | manually rotating the stabilizer trim wheel | — | 已对齐 | 高 |
| main electric stabilizer trim | 安定面主电动配平 | 主电动安定面配平 | 系统功能 | FCOM | 飞行操纵 | main electric and autopilot stabilizer trim | 与自动驾驶安定面配平成对 | 已对齐 | 高 |
| mach trim system | 马赫配平系统 | — | 系统 | FCOM | 飞行操纵 | Mach Trim System | — | 已对齐 | 高 |
| mach trim actuator | 马赫配平作动器 | 马赫配平伺服器 | 作动部件 | FCOM | 飞行操纵 | compute a Mach trim actuator position | 中文版作“伺服器”；actuator 通常作“作动器” | 风格候选 | 中 |
| elevator feel and centering unit | 升降舵感觉和定中组件 | — | 机械部件 | FCOM | 飞行操纵 | repositions the elevator feel and centering unit | — | 已对齐 | 高 |
| speed trim system (sts) | 速度配平系统（STS） | — | 系统 | FCOM | 飞行操纵 | Speed Trim System | — | 已对齐 | 高 |
| yaw damper | 偏航阻尼器 | — | 系统 | FCOM | 飞行操纵 | YAW DAMPER switch | — | 已对齐 | 高 |
| standby rudder | 备用方向舵 | — | 系统功能 | FCOM | 飞行操纵 | STBY RUD ON light | — | 已对齐 | 高 |
| flap load relief | 襟翼卸载 | 襟翼载荷释放 | 系统功能 | FCOM | 飞行操纵 | Flap Load Relief | — | 已对齐 | 高 |
| autoslats | 自动缝翼 | — | 系统功能 | FCOM | 飞行操纵 | Autoslats | — | 已对齐 | 高 |
| asymmetry and skew detection | 不对称和偏斜探测 | — | 保护功能 | FCOM | 飞行操纵 | Asymmetry and Skew Detection and Protection | asymmetry 与 skew 不合并 | 已对齐 | 高 |
| flap gates | 襟翼手柄卡槽 | 襟翼卡槽 | 机械部件 | FCOM | 飞行操纵 | Flap Gates | — | 已对齐 | 高 |
| alternate extension | 备用放出 | — | 操作方式 | FCOM | 飞行操纵 | Alternate Extension | — | 已对齐 | 高 |
| flap and slat sequencing | 襟翼和缝翼顺序 | — | 系统逻辑 | FCOM | 飞行操纵 | Flap and Slat Sequencing | — | 已对齐 | 高 |
| flight control surface position indicator | 飞行操纵舵面位置指示器 | — | 指示器 | FCOM | 飞行操纵 | Flight Control Surface Position Indicator | — | 已对齐 | 高 |
| leading edge flaps extended (le flaps ext) light | 前缘襟翼放出（LE FLAPS EXT）灯 | — | 指示灯 | FCOM | 飞行操纵 | LE FLAPS EXT light | — | 已对齐 | 高 |
| redundant hydraulic sources | 余度液压源 | 冗余液压源 | 系统特性 | FCOM | 飞行操纵 | powered by redundant hydraulic sources | redundant 指余度；中文版作“充裕的液压源”，改变了含义 | 风格候选 | 中 |

## 高复用句式框架

| English pattern | 中文框架 | 控制点 |
|---|---|---|
| Either X can operate all Y. | 任一 X 都可操纵所有 Y。 | can 为能力，不写成“同时操纵” |
| X may be operated manually if required. | 如需要，可人工操纵 X。 | may 保持许可性 |
| X may be operated by Y if Z pressure is not available. | 如果 Z 压力不可用，X 可由 Y 操纵。 | pressure is not available 不简化为“系统不工作” |
| In the event X fails, Y can be operated electrically. | X 失效时，Y 可电动操纵。 | — |
| Under certain conditions X automatically powers Y. | 在某些情况下，X 自动向 Y 供压。 | 不补写具体条件 |
| When the X lever is actuated, A extend on the ground and only B extend in the air. | 操纵 X 手柄时，在地面 A 放出，在空中仅 B 放出。 | “仅”只修饰空中分支 |
| Caution should be exercised when X, as they greatly increase Y. | X 时应当谨慎，因为这会大大增加 Y。 | should 不升级为“要特别注意” |
| Moving X beyond Y causes buffeting and is prohibited in flight. | 将 X 移过 Y 会引起抖振，空中禁止。 | prohibited 保留禁止强度 |

## 易混边界

- speed brake（功能、手柄）与 spoiler（舵面）不同；flight spoiler 与 ground spoiler 的放出条件不同，不能合并。
- control wheel 是驾驶盘，control column 是驾驶杆，stabilizer trim wheel 是配平轮，三者不能统一成“操纵杆”。
- trim、trim cutout、trim override 分别是配平、配平切断、配平超控，不互换。
- 中文版把“Caution should be exercised”译成“要特别注意”，程度被加强；should 保持建议强度。
- redundant 译“余度／冗余”，不译“充裕”。
