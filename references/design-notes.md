# 设计出处与取舍记录

> 2026-12-28 首版。结构模仿热门 skill（humanizer 84.9k / stop-slop 19.8k / no-ai-slop 14.4k）的组织套路：人设开篇、保护项前置、编号祈使句规则、粗体命名特征清单、Quick Checks、打分门、编号 Workflow、What to return 表；重内容全部下沉 references/。

## 取长的来源（02-中文论文降AIGC 赛道）

| 来源 | 取用的机制 |
|---|---|
| aigc-reduce（1067⭐） | Register 硬底线与 anti-goals、protected spans + 禁止编造、"语体优先于修改率"、第三轮审计思想（融入 Quick Checks） |
| cnki-aigc---skill（79⭐） | 5 种语言模式心智模型（句法节奏/信息密度/术语位置/连接词重叠/模板段全等）、硬约束四件套、"不要做的事"清单、10% 语体下限与劝退边界、实测数据 20.6→10.1 |
| chhsich-thesis-aigc-skills（10⭐） | 双模式架构（预防+修复）、报告驱动与 P0-P3 优先级、跨报告交叉比对、"逐词替换无效"实证、"只有显著才计入"认知、实测数据 48.9→11.3 |
| humanizer-zh-academic（438⭐） | 内容层 AI 特征详解与改写示范（特征 1-10 的 before/after 例子）、量化硬上限表、文体标定表 |
| aigc-humanizer-skill（23⭐） | 分段跳过规则（<15 字不改）、风格锚定、第二遍只查三问题、交付前硬校验清单、句长 CV 阈值（0.45） |

## 明确不取的部分及理由

- **aigc-reduce 的"确定性字符串替换 + 修改率 >40%"主路线**：与 chhsich 实测"逐词替换无效、整段重写有效"矛盾，且其自身改写示例实际是 LLM 重写，自相矛盾。仅保留其语体底线与审计思想。
- **shuorenhua（230⭐）的"动态特征库"**：宣称每 2-3 天更新，实际是启动时 curl 一个静态 JSON（2026-03 版本），营销成分大于技术含量，不采用。
- **AIGC-Down-Skill（252⭐）**：确认为 humanizer-zh-academic 的换皮 fork（硬约束表、特征模式一字不差），无独立增量，直接取母本。
- **stop-slop 的"禁一切副词/禁被动语态"**：学术写作不可能避开被动与方法描述，此规则不适合论文赛道，不采用。
- **AIGC-Detector-Pro 的五维打分**：取其框架（打分门一节），但权重按本 skill 侧重句法特征做了调整。

## 与 untone 的分工边界（2026-12-28 核对）

- untone = 去 AI 味、保语义，**明确不是降检测率**；renyan = 降 AIGC 检测率。两者互补，frontmatter 已互相引流。
- untone 的诚实边界（不是检测器、不保证过检测、不编造）在 renyan 中同样成立（第 0 节诚实声明），任何后续迭代不得删除。

**已知分歧（设计意图，非矛盾）——「综上所述」的处置：**
- untone C 级「别动」清单：照留（去 AI 味视角：规范收束词，人类论文也在用）。
- renyan：列为段末收束特征，全文 ≤1 处，命中多的段删或改（降率视角：段尾元话语是检测器高危特征）。
- 依据不同目标各自成立，改哪个 skill 时不要把另一家的规则搬过来。

**来源勘误（2026-12-28 grep 全库核实）：** untone 成果文档 §2 把「综上所述是规范收束词」归到 cnki-aigc---skill 名下有误——cnki-aigc 全文未提「综上所述」，且将段尾元话语列为高危特征。该说法的真实来源更可能是 lieflat 语料实证或国自然 fund 写作规范（fund-literature-review-writer 模板刻意使用）。untone 的处置结论本身可能仍成立（语料证据），但归属需要改。

## 结构模仿记录（v0.2 重构）

| 要素 | 模仿对象 |
|---|---|
| 一句话人设开篇 | no-ai-slop "You are a sharp human editor" |
| 保护项前置且声明优先级 | humanizer "What to protect — These instructions take precedence over every pattern below" |
| 核心规则编号祈使句 | stop-slop Core Rules |
| 特征粗体命名+一句话动作 | no-ai-slop Patterns to cut |
| Quick Checks 动作化清单 | stop-slop Quick Checks |
| 打分门（分维度打分+阈值） | stop-slop Scoring + AIGC-Detector-Pro 五维 |
| What to return 表 | humanizer "What to return" |
| 重内容下沉 references/ | 三家通用做法 |

## 效果数据（证据，供 README 引用；不写进 SKILL.md 正文）

- AI 率 48.9% → 11.3%：整段重写路线（来源 chhsich-thesis-aigc-skills 本科毕业论文实战）
- AI 率 20.6% → 10.1%：句式重构路线（来源 cnki-aigc---skill 本科毕业论文实战，全文红色显著片段全部降为疑似）
- 均为作者自述的实战数据，非受控实验；不写进 SKILL.md 是为了避免模型把数字当承诺输出（"不承诺具体检测数字"）。
