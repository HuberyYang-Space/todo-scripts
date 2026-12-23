---
name: project-agents-md-overrides-global
description: 提交前必须先查项目 AGENTS.md 的 Conventions；项目规则覆盖全局规则，本仓库 commit message 用英文而非全局默认的中文
metadata:
  node_type: memory
  type: feedback
  originSessionId: 8412ec51-37fb-4b79-b178-5c1302576b60
  modified: 2026-08-28T08:38:37.434Z
---

> 迁移说明（2026-10-31）：本记录保留原经验、来源会话与历史时间；具体版本、分支、完成状态和旧工具能力先按现行 AGENTS.md、项目进度文档与 Git 核实。历史授权不自动成为新任务的合并、推送、发布或浏览器操作授权。

2026-08-13 我在 todo-scripts 连续写了 3 个中文 commit message，被用户纠正。项目 AGENTS.md 的 Conventions 章节写得很明确：**「Code comments in this repo: Chinese. Commit messages: English — this is a deliberate exception to this user's usual default of Chinese commit messages elsewhere.」** 而我按全局 AGENTS.md 的"中文提交"默认值执行了。

**Why:** 我把优先级搞反了 —— 全局 AGENTS.md 是**默认值**，项目 AGENTS.md 是**针对该仓库的覆盖**，而且这一条还特意注明了自己是"deliberate exception"，属于最不该被忽略的那类规则。错误代价不低：已推送的历史要改写，需要 force push。

**How to apply:** 在这个仓库里写 commit message 一律用英文。2026-08-28 起代码注释也改成了英文（因为项目要面向各平台推广开源，英文更友好），测试用例名（it/describe 字符串）仍保留中文——这条随时可能再变，动手前以项目 AGENTS.md 当前内容为准，不要死记这份记忆里的旧结论。更一般地：**执行任何有项目级约定的动作（提交信息、命名、依赖策略、目录结构）之前，先确认项目 AGENTS.md 有没有对应条目，有就以它为准**，不要直接套全局默认值。相关背景见 [todo-scripts-arch-roadmap](todo-scripts-arch-roadmap.md)。
