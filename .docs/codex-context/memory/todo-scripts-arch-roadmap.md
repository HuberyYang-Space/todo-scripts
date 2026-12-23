---
name: todo-scripts-arch-roadmap
description: todo-scripts 2026-08 架构改进的六个候选（C1-C6）、已定的顺序与进度
metadata:
  node_type: memory
  type: project
  originSessionId: 8412ec51-37fb-4b79-b178-5c1302576b60
  modified: 2026-08-13T01:23:59.455Z
---

> 迁移说明（2026-10-31）：本记录保留原经验、来源会话与历史时间；具体版本、分支、完成状态和旧工具能力先按现行 AGENTS.md、项目进度文档与 Git 核实。历史授权不自动成为新任务的合并、推送、发布或浏览器操作授权。

2026-08-13 用 `$improve-codebase-architecture` 梳理出 6 个候选，约定顺序：**C1 → C3 → C2 → C4 →（C5 等第二个脚本再做）→ C6 再评估**。

- **C1 收回进程退出**（已完成 2026-08-13）：`src/utils` 的 5 处 `process.exit` 改为抛 `ScriptError`，收口在 `bin/index.js` 唯一一处；`getPackageJSON()` 返回类型收窄为非空。
- **C3 拆 `checkPackage`**（已完成 2026-08-13）：拆成 `ensureInstalled` / `isInstalled`，删掉死代码 `importPkg` + `ModuleDesc`。
- **C2 PackageManager module**（已完成 2026-08-13）：新建 `src/utils/package-manager.ts`，各包管理器差异集中到一张 `SPECS` 表；`utils ⇄ constants` 循环 import 已切断（hook 构造器移回 `commitlint-init.ts`）。**顺带修掉一个真 bug**：非 monorepo 的 yarn 项目此前生成 `yarn install <pkg> --save-dev`，被 yarn v1 直接拒绝（"install has been replaced with add"），等于工具对 yarn 用户完全不可用；现在是 `yarn add <pkg> --dev`，已端到端实测。bun/deno 的写法依据官方文档编写，**未在本机验证**（bun 装包在受限网络下会挂起）。
- **C4 干掉 `__hubery__:fix`**（已完成 2026-08-13）：改为 `pm.exec(..., { allowFailure: true })`，对用户 package.json 的写入从 3 次降到 1 次。同时删掉了没有调用点的 `pm.run`。
- **C5 脚本注册表**（已完成 2026-08-13）：新建 `src/registry.ts`（**不能放 `src/scripts/` 下**——那里的 `**.ts` 是 tsdown 的 entry glob，会被当成独立入口打包）。顺带修好了 `hubery --help`（此前参数从 `argv.slice(3)` 解析，不带脚本名时静默无效），并消除了 `invalid import "./${script}.js"` 的构建警告。
- **C6 `init()` 决定/执行分离**（收窄版，已完成 2026-08-13）：**完整的 plan/apply 拆分不成立** —— `husky init` 会自己创建 `.husky/pre-commit`，而"钩子是否跳过写入"的判断依赖这次执行的副作用，无法提前到纯函数里算；强行拆会让 apply 保留分支，正好破坏当初约定的成立前提。最终只抽出真正纯的部分：`planSetup()`（依赖清单 / 配置文件名与内容 / 钩子内容）与 `patchPackageJSON()`（不可变），顺序相关的部分留在 `init()` 里可见。

**Why:** 顺序不是随意的——C1 的错误契约是 C3 类型化简、C4 失败清理的前提；C4 依赖 C2 的 `pm.exec`。

架构收尾后（同日）统一修完了一批既有 bug（commit `c3ffce0`）。其中最关键的一条**必须记住**：**husky 9 的 `init` 是无条件覆写 `.husky/pre-commit`**（`husky/bin.js` 里没有任何存在性判断，已实测确认）。所以只判断「文件是否已存在」不够——用户手写的钩子在 `husky init` 那一步就已经被销毁了，之后再跳过写入只会让文件停留在 husky 生成的 `npm test`，而提示语还宣称保留了用户配置。正确做法是**在 `husky init` 之前把已有钩子的内容读出来，之后原样写回**。

同批修复：`isInstalled` 只看 `node_modules` 会被提升的传递依赖骗过 → 换成 `hasDependency`（要求「已声明 + 已安装」同时成立）；`config` / `config.commitizen` / `lint-staged` 三处从整体覆盖改为不覆盖用户已有值；生成的 lint-staged 命令去掉末尾 `.`（否则对整个仓库跑 eslint，正是全局 AGENTS.md 里那条规则）。

**一条定性更正**：当时我把 `build:prod` 引用 `test:run` 说成"既有 bug"是错的——HEAD 上两个脚本都在、引用有效，那只是工作区里一次做了一半的脚本改名。

**遗留的可选项**：bug #1 修好后，C6 完整 plan/apply 拆分的阻塞已经消失——钩子存在性快照现在可以提前算，理论上能并进 plan。目前仍是收窄版（`planSetup` + `patchPackageJSON`），要不要继续深化取决于是否真有需求，不必主动做。

**How to apply:** 六项架构改进 + 4 条 bug 均已完成并提交。继续这条线之前先看 git log 确认当前状态。

评审报告（临时文件，可能已被系统清理）：`$TMPDIR/architecture-review-20260813-075749.html`
