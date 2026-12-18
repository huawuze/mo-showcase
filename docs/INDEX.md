# mo-showcase · 展示页工作区（INDEX）

> 入口：本文件 ｜ 状态真源：本文件「一、当前阶段」
> 线上：DaYou `https://mo.moask.cc/showcase` ｜ GitHub Pages `https://huawuze.github.io/mo-showcase/`

## 一、当前阶段

| 项 | 内容 |
|---|---|
| 当前阶段 | 维护态 · v4.2 已上线 + 视觉 v1.3.1（2026-12-18 收项） |
| 下一步 | 下次版本升级（v4.3）：按 `mo-session-end` §0.3 四步加卡 → §0.5 跑 `showcase-push.sh` → 双端 200 验证 |
| 阻塞 | 无 |

## 一·五、L2 速览

- 推送只走 `bash C:/software/.claude/scripts/showcase-push.sh`（禁止手搓；分支保护要求当前在 `main`）
- 数据源 `C:/software/.claude/cache/mo-showcase-data.json`（`generate-showcase-data.py` 生成，源缺失 fail-loud；发布前有数据闸）
- favicon 为 data URI 内联（源 `favicon.svg` → `inject-inline.py`；禁止改回相对路径外链）
- 视觉规范/验收：`mo-session-end` §0.3（大众化文案 ≤200 字 + 每版微动效 + 页面级动效四件 + 视觉改版七项必查）
- 版本记录：`VERSION.md`（视觉版本与功能版本分开记）

## 二、文件地图

| 文件 | 用途 |
|---|---|
| `index.html` | 单文件展示页（VERSIONS 数据驱动；logo / data / favicon 均内联） |
| `data.json` | 实时数据（由推送脚本自动生成，勿手改） |
| `favicon.svg` | 站点图标单源（推送时自动内联进 index.html） |
| `VERSION.md` | 展示页自身版本史（视觉版本 v1.2.0 / v1.3.0 / v1.3.1 …） |
| `VERSION-GRAPH.md` | 版本星座五线归属 |
| `PAGES-DEPLOY.md` | Cloudflare Pages 第三条入口 |
| `README.md` | 项目说明（口径以本 INDEX 为准） |

## 三、推送链路（真源）

`board-refresh.sh`（全量）/ 手动 → `showcase-push.sh`：
maintain → generate → cp → 数据闸 → inject-inline → favicon 内联校验 → scp DaYou → `git push origin main` → `showcase-health-check.sh`

**下一轮** = 下次版本升级 v4.3：changelog 首行 = `VERSIONS[0].v` = data.json version → 加卡 → `showcase-push.sh` → 双端 200

## 四、收项口径（通用 closeout-check 模板项）

本项目为单文件静态展示页（无 db/api/web 模板/ingest/scripts 目录），通用 `closeout-check.py` 模板清单中的
`docs/HANDOFF-*.md / ARCHITECTURE-ROADMAP.md / ui-spec.md / data-dictionary.md / data-flow.md / rollback-runbook.md`
**不适用**（不建空文档）。真源以本文件 + `VERSION.md` + `PAGES-DEPLOY.md` + `README.md` + `mo-session-end` §0.3/§0.5 为准；
验收 = `fe_taste_lint --mandatory --gate 2` 11/11 + `showcase-health-check.sh` ALL OK + 双端 200。
