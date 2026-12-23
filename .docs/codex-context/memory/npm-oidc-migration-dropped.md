---
name: npm-oidc-migration-dropped
description: todo-scripts 决定不把 npm publish 迁到 CI（OIDC/Trusted Publishing），发版流程保持现状；附已查证的前置条件备查
metadata:
  node_type: memory
  type: project
  originSessionId: 1deac348-5a34-456b-851c-0b34b37ab731
  modified: 2026-09-07T01:51:11.141Z
---

> 迁移说明（2026-10-31）：本记录保留原经验、来源会话与历史时间；具体版本、分支、完成状态和旧工具能力先按现行 AGENTS.md、项目进度文档与 Git 核实。历史授权不自动成为新任务的合并、推送、发布或浏览器操作授权。

2026-09-07，Hubery 决定 `@huberyyang/todo-scripts` 的**发版流程保持现状、不再调整**：本地
`pnpm release` → `bumpp` 打 tag 并推送 → `release.yml` 生成 GitHub Release，`npm publish` 继续在本地跑。
ROADMAP 里的 HB-30 已标 ❌ 放弃，HB-26（release-init 的 OIDC 变体）同步删掉了「把本仓库自己迁过去
dogfood」那半——那条只剩「给使用者生成模板」的能力。

**Why**：这是个明确的取舍而不是遗忘。代价是 npm 上的包继续没有 provenance 证明（本仓库是 PUBLIC，
本可以自动获得），收益是不动一套已经稳定跑通的流程。此前（2026-09-01，v1.2.0 后）的记录是「已决定要做、
推迟到下个版本」，现在推翻了那个决定。

**How to apply**：不要再把 OIDC 迁移当待办提出来，也不要在改 `release.yml` 时"顺手"加 `id-token: write`
或把 publish 挪进 CI。Hubery 重新提起时才做，那时下面的查证结论直接可用，不必重新调研。

已完成的前置条件（保留，因为它本身修的是真 bug）：
- `repository.url` 已从 `Hub-yang/todo-scripts` 修正为 `HuberyYang-Space/todo-scripts`（提交 2cd75dc）。
  仓库转移过，GitHub 有重定向所以一直没暴露，但 npm 生成 provenance 时是**字符串比对**
  `repository.url` 与 `GITHUB_REPOSITORY`。

剩余前置条件（截至 2026-09-01 已查证，重开时从这里接着做）：
1. CI 里必须用 `npm publish`，**不能用 `pnpm publish`**。pnpm 自 11.0.8 起 OIDC publish 有回归
   （404 / auth 不成功，pnpm 10 正常），pnpm#11513 已由 PR #11526 修复，但本项目 pin 的是
   pnpm@11.23.0，未确认是否含该修复。依赖照旧用 pnpm 装，只有 publish 那步走 npm。
2. workflow 要加**显式 `pnpm build`**。现在 `dist/` 是 `pnpm test:e2e` 的 globalSetup 顺带产出的
   副作用，把发布产物挂在测试副作用上，一旦 e2e 改配置或加 `E2E_SKIP_BUILD=1` 就会发空包。
3. `permissions` 加 `id-token: write`（保留 `contents: write` 给 changelogithub）。
   npm CLI 需 ≥ 11.5.1、Node ≥ 22.14。
4. **publish 幂等保护**：加了 publish 后，`workflow_dispatch` 补发路径会重跑 publish，
   版本已存在 → 403 → 整个补发挂掉，等于把补发能力废了。publish 前要先查 registry 上是否已有该版本。
5. 需要在 npmjs.com 手动登记 trusted publisher：org/user + repo 名 + workflow 文件名
   （`release.yml`，含扩展名，**大小写敏感必须精确**）+ 允许的动作。配错的表现是 OIDC 403，报错不直观。

相关：[todo-scripts-arch-roadmap](todo-scripts-arch-roadmap.md)、[project-agents-md-overrides-global](project-agents-md-overrides-global.md)
