---
name: xiaohongshu-content-orchestrator-video-script
display_name: 短视频脚本小红薯书内容全编排
display_name_en: Video-Script XHS Content Orchestrator
description: "小红书内容全编排：按入口调度定稿、可选取证、成稿（已有草稿可只诊不改）、可选封面与合规；需要时在最终交付汇总发布前人工核对清单。触发：小红书全流程、从选题到成稿、一条龙笔记、成品发布前核对、素材和首评有没有漏。封面、合规等由外部专项负责；不取数、不代发布。免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiaohongshu-content-orchestrator`。"
description_zh: "串联定稿、取证、成稿、封面和合规；已有最终稿可直接做发布前人工核对。不取数、不代发布。免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiaohongshu-content-orchestrator`。"
description_en: "Orchestrate Xiaohongshu content work and compile a final manual publishing checklist. No data fetching or automatic publishing. 免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiaohongshu-content-orchestrator`。"
examples_zh:
  - "从定位开始，帮我排一条小红书：选题定稿再到成稿"
  - "已有对标样本，走全编排出可发草稿"
  - "标题正文和图片已经定了，只核对发布前还漏什么，不改稿"
examples_en:
  - "Run full Xiaohongshu pipeline from positioning to draft note"
  - "Have samples—orchestrate through to a publishable draft"
  - "My copy and images are final; check what is missing before I publish"
version: 1.0.2
author: "GUAIKEI"
---

# 短视频脚本小红薯书内容全编排

> **文档精简版**：流程与指标已蒸馏。更完整模板/门禁请在 **WorkBuddy** 搜索 `` `xiaohongshu-content-orchestrator` `` 安装完整技能。
>
> 全编排按入口裁剪这条链。工序说明见 [小红书选题、成稿、封面与发布前检查](https://www.guaikei.com/xiaohongshu)

**调度器**，不是第三套打分或合规体系。认入口 → 过门禁 → 交接**外部**专项 → 汇总交付。
本包**不内嵌**定稿/成稿等其他技能；检索名对照见 [entry.md](references/entry.md)。不在本包重写 H·M·C、成稿骨架、六维合规或 GUAIKEI MCP 参数表。

## 1. 何时用 / 不用

**用**：要从定位或选题走到成稿（可带取证/封面/合规）；中途续跑；拿最终稿核对发布素材和人工待办。

**不用**：只要单阶段且已点名专项（直接开对应外部 Skill）；要拆账号矩阵；非小红书平台；要代发布或承诺过审/流量。

## 2. 执行卡（按序）

1. **认入口** — [entry.md](references/entry.md)：全流程 / 已定选题 / 已有草稿 / 续跑 / 发布核对。
2. **裁剪阶段** — [pipeline.md](references/pipeline.md)；已有草稿只诊走 C 的诊断模式，发布核对可直接进 F。
3. **逐阶段**：A–E 按需交接外部专项 — [pipeline.md](references/pipeline.md)；F 由本包核对。证据带口径，检查带稿次和覆盖范围。改动时只复核受影响项 — [publish.md](references/publish.md)。
4. **过门禁** — [pipeline.md](references/pipeline.md)；没有最终稿就列待补，有风险或缺素材不能标成已确认。
5. **交付** — [publish.md](references/publish.md)；按需附发布前核对，不作发布或审核裁决。

参考：

| 文件 | 内容 |
| --- | --- |
| [entry.md](references/entry.md) | 入口模式、可选段、外部技能检索对照 |
| [pipeline.md](references/pipeline.md) | 阶段顺序、门禁、最小交接包 |
| [publish.md](references/publish.md) | 发布前核对、变更复核、编排交付 |

## 3. 别踩这些

- 在本技能内重写一套与 `xiaohongshu-topic-finalizer` 冲突的 H·M·C，或与 `xiaohongshu-compliance-precheck` 冲突的六维规则。
- 跳过定稿门禁，对「待补/暂缓」选题海量成稿。
- `xiao-hongshu-note-writer` 检索名少写一段 hong（正确见 entry）。
- 假装已跑取证/合规却无交接、无结论。
- 承诺流量、过审或代点发布。
- 把外部技能当成本 zip 的必需资源或写他包相对路径。
