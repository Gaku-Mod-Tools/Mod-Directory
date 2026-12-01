# Mod-Directory Agent 指南

本仓库是《学园偶像大师》PC DMM 版社区项目目录。

所有用户可见文档默认使用简体中文。

## 信息入口

- `README.md`：全部项目及其简介。
- `projects/`：部分大型项目的维护关系、开发路线和协作入口。

## 事实来源

1. Mod-Directory 仅维护项目索引和简要规划，不复制其他仓库的完整技术文档。
2. 功能实现、当前 API、发行版本和使用方法，以对应项目自己的仓库为准。
3. `projects/*.md` 不应包含需要持续同步的详细源码结构、接口清单或实现细节。
4. 发现信息冲突时，应检查项目的实际仓库，不得自行猜测。

## 项目关系

- 同一个项目可以存在多个独立维护的 Fork。
- Fork、衍生项目和 Git Branch 必须区分。
- 项目负责人不等于 GitHub 仓库所有者，也不等于 Contributors 列表。
- 不得擅自认定其他开发者的项目属于 Gaku-Mod-Tools 官方维护范围。

## 修改目录

1. 优先修改 `README.md` 中的项目索引。
2. 仅在项目确实需要展示维护关系、开发路线或衍生项目时创建详情页。
3. 没有详情页的项目直接链接到自己的仓库。
4. 项目描述应简洁，不应复制上游 README。
5. 自动发现的新项目需要核实仓库、定位和维护状态。
6. 未经人工批准，不得自动将新项目加入正式目录。
7. 不得覆盖项目维护者人工确认的规划与描述。

## 仓库工作流与扫描工具

- 本仓库采用单分支 `main` 模式（无 `dev` 分支）；未经明确授权不得推送远端。
- **检查点提交边界**：`feat/<name>` 与 `fix/<name>` 完成一轮修改后自动本地提交保持工作区干净；`main` 分支按审阅与当前任务授权执行本地提交。
- **PR 规范**：对外或上游协作提交 PR 时，默认不夹带无关本地配置或 `AGENTS.md` 等本地代理规约文档。
- `tools/sweep_github.py` 用于社区仓库增量巡检与日期刷新：
  - `python tools/sweep_github.py --out scan-report.md`：生成供人工审阅的增量扫描报告，**不会**自动修改 `README.md` 条目；支持 `--init-state` 与 `--ignore <owner/repo>`。
  - `python tools/sweep_github.py --update-dates`：刷新 `README.md` 顶部维护日期及各项目全分支最新提交日期。
- `.scan-state.json` 与 `scan-report.md`（及 `__pycache__/`、`*.pyc`）均为本地 gitignore 产物，不得提交进仓库。
