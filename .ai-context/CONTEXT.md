# CONTEXT — Overwatch-2-Hero-Counters

> 唯一入口文件。任何 Agent（AI Agent，智能体）接手前必须先读本文件，再读 `TODO.md` 与最近一篇 `log/`。
> 全局规则：`c:\Users\73476\.config\opencode\AGENTS.md`（缩写需附全名释义、下一步操作带序号、浮层阴影无偏移、React 弹窗用 createPortal 等）。

## 1. 项目定位

common Projects/Overwatch-2-Hero-Counters-Object/Overwatch-2-Hero-Counters（远端 `cyrus123456/Overwatch-2-Hero-Counters`）。技术栈：React、Vite、Tailwind CSS、TypeScript、Cloudflare Workers。归属：自有项目，`.ai-context/` 建议纳入版本控制。

## 2. 当前目标

<!-- 待填充：本阶段要达成的具体结果。首次接手时由人与 Agent 共同确认后写入。 -->

## 3. 已完成

<!-- 待填充：带日期的事实清单，只写结论不写过程。 -->

## 4. 进行中

<!-- 待填充：谁在做、做到哪、卡在哪。无进行中任务时写「无」。 -->

## 5. 下一步（可直接执行）

1. <!-- 待填充：具体动作，带可验证的完成标准 -->

## 6. 关键决策摘要

- 暂无。决策写入 `DECISIONS.md` 后，在此按一行一条汇总并指向对应标题。

## 7. 已知问题 / 坑

- 暂无

## 8. 关键文件地图

| 文件 | 作用 |
| --- | --- |
| `package.json` | 依赖与脚本 |
| `vite.config.ts` | Vite 构建配置 |
| `tsconfig.json` | TypeScript 配置 |
| `tailwind.config.js` | Tailwind 配置（v3） |
| `AGENTS.md` | 项目规则（引用全局规则） |
| `README.md` | 项目说明 |
| `wrangler.jsonc` | Cloudflare Workers 配置 |
| `.env.example` | 环境变量样例（禁止提交真实 .env） |
| `src/` | 主要源码目录 |
| `worker/` | 主要源码目录 |

## 9. 运行与验证命令

```bash
npm run dev  # 本地开发
npm run build  # 构建
npm run lint  # 静态检查
npm run deploy  # 部署
```

## 10. 更新记录

- 2026-11-28 06:34 — 初始化 `.ai-context/` 骨架，技术栈与命令由脚本自动探测 — WorkBuddy
