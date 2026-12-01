# AGENTS.md — flight-doc-translate

任何 AI 助手接手本仓库时**首先读本文件**，再按 `SKILL.md` 执行。本文件只讲能力边界与仓库红线，翻译规则一律以 `SKILL.md` 及 `references/` 为准。

## 一、能力与交付

正式翻译按 `references/preflight_review.md` 检查本次所需的 DOCX、源 PDF、渲染及 CJK 字体能力；维护 Skill 或讨论术语不运行整套制作自检。沿用本任务中已验证且未变化的运行时，不把旧安装记录当作当前证明。

实际文档仍须内容双遍复核、结构检查和全页视觉 QA。缺失能力只阻断相关阶段；未经用户接受不得以文本代替约定 DOCX，未通过视觉 QA 不称终稿。发布包校验留在推送前执行。

## 三、规则真源与加载顺序

翻译或校订航空内容时完整读取：`references/fidelity.md`（内容最高优先级）→ `references/standing_decisions.md`（长期决策，已有结论不得重复提问）→ `references/source_authority.md`（事实来源与措辞优先级）。

正式资料另读 `references/preflight_review.md`；需要生成或校订 DOCX 时再读 `references/docx_production.md` 和 `references/layout_optimization.md`（版式优化默认执行，见 SD-6）。其余按 `SKILL.md`「按任务加载参考资料」一节定向加载，**不得因孤立词命中就加载全部参考文件**。

优先级：`fidelity.md` 中未被 `standing_decisions.md` 明确写明「覆盖」的条款始终是硬约束。**SD 编号只表示关联，可能是收紧也可能是澄清，不自动代表放宽。**

## 四、执行约定

遵守用户停止点和本 Skill 的版本审核关口；在已授权范围内完成任务，不重复询问。仅用户明确要求时委派子代理。凭据由用户本地处理；如实报告实际验证和未覆盖项。风险在首次相关操作前说明，条件未变时不重复。

初始方案和终稿前确认的触发、例外及长期决策按 `SKILL.md` 与 `references/preflight_review.md` 执行。

## 五、本仓库红线

1. **本仓库是公开的。** 只保存工作流、短术语和抽象句式；**不得包含**源 PDF、抽取文本、页面图像、连续手册正文、具体运行限制值、组织身份、内部编号、机号、本地路径或文件哈希。
2. **推送前跑 `python3 scripts/validate_package.py`。** CI 的 `--structural-only` 仅覆盖包结构等公开检查，不替代本机完整发布检查。 它包含组织身份检查，关键词表读取仓库外的 `~/.leakscan-keywords` 或 `FLIGHT_DOC_LEAKSCAN_KEYWORDS` 指定路径。**关键词表缺失时校验器会报错并非零退出——那是设计如此，不要绕过。**
3. **忠实性六条**以 `references/fidelity.md` 为准，此处不复述。违反任一条即为不合格译本。
4. **原文疑点照译 + 报告**：疑似笔误、内部矛盾、错号一律照原文译，不加译注（SD-3），进终稿前确认与交付说明的「原文疑点清单」。**不得静默改正，也不得静默略过。**
5. **译本不得作为运行依据。** 交付说明必须原样包含「本译文未经技术复核，仅供学习参考，不得作为运行依据。」按 SD-4 该声明不写入纸面，但交付说明中是硬约束。
6. **改动能否持久，取决于环境，先确认再承诺**：
   - **Codex（本机 `~/.codex/skills/flight-doc-translate/`）**：加载目录可能是安装副本、符号链接或 Git 检出，先实测；永久规则在正式仓库修改并验证发布，再从确定提交同步安装。修改副本不等于已发布。
   - **Claude Code 本机（`~/.claude/skills/flight-doc-translate/`）**：从正式仓库确定提交复制安装（不含 `.git`、`node_modules`），与 Codex 安装同批同步；改动先进仓库，不直接改安装副本。
   - **Claude 网页端（`/mnt/skills/…`）**：该目录的改动**只在当次会话有效**，不跨会话。规则变更须产出增补包由用户替换一次，**不得暗示会自动生效**。
   - 两个环境的副本会各自漂移。改完一侧后按 `reference_ingestion.md` 第三阶段第 4 条核对另一侧，不要假定已同步。
7. **推送前先 `git fetch` 比对远端。**
