# eggclock 预约计时小助手 · Agent 约定

- 简介：算电蒸锅「预约几个小时」的小工具 —— 输入现在时间 + 蒸什么 + 几点想吃，给出预约设定小时数（宁早不晚，向下取整到 0.5h）
- 技术栈：单文件 `index.html`（React 18 UMD + Babel standalone + Tailwind CDN，浏览器内编译 JSX，无构建步骤）
- 线上：https://eggclock.pages.dev （CF Pages 项目 `eggclock`，GitHub main 自动部署）
- GitHub：https://github.com/jackwude/eggclock （public）
- 路径：`~/.hermes/workspace/projects/eggclock`
- 历史：原在 iCloud `Anti-gravity/eggclock`（.git 被 iCloud 同步撕裂），2026-12-15 从 GitHub 重新 clone 迁入 workspace，设计笔记搬到 `docs/design-notes/`

## 命令

- 本地预览：`python3 -m http.server 8080`（在项目根目录，打开 http://localhost:8080）
- 测试：暂无自动化测试。改完必须本地浏览器冒烟：改时间/滑块 → 看「预约计时建议」与「预期结果」是否刷新
- 部署：`npx wrangler pages deploy . --project-name eggclock --branch main`（token 见 `~/.zshrc` 的 `CLOUDFLARE_API_TOKEN`；非交互环境直接跑 `npx wrangler` 会因 oauth 过期失败，须显式传 `CLOUDFLARE_API_TOKEN`）
- 或：push 到 GitHub main → CF Pages 自动部署

## 代码结构

- `index.html` 全部逻辑都在这一个文件里：
  - `FOOD_LIST`：食物配置（蒸蛋 25 分钟 / 豆浆 20 分钟）
  - `App()`：全部状态与 UI
  - `calculateSetting()`：核心算法
  - `COOK_MIN/COOK_MAX/COOK_STEP`（10/60/5）、`TIME_STEP_MINUTES`（5）、`TIME_MINUTES_MAX`（23*60+55）
- `docs/design-notes/`：历史设计笔记（.trae 迁移来的 4 篇，讲步长/跨天/进度条改造）

## 关键约定

- **核心算法不可随意改**：`diffHours` 向下取整到 0.5h（`Math.floor(diffHours * 2) / 2`）—— 电蒸锅预约只能按半小时设，宁可早熟靠保温，不能晚
- 若「开始烹饪时间已过」→ 推荐 0.0，并给出从现在起算的完成时间
- 跨天规则：`当前时间 <= 今天目标时刻` 默认今天，否则明天；手动选「今天」但时刻已过时自动切明天
- 时间粒度统一 5 分钟（目标时刻滑块、烹饪时长滑块都用 5 分钟步长）；`datetime-local` 带 `step="300"`
- 单文件 + CDN 引入是刻意选择（零构建、随手改），不要擅自引入 Vite/构建链
- 改完要 `git commit`（Conventional commits）；推 GitHub main 前确认线上同步

## 开发日志

- 2026-12-15：从 iCloud 迁入 workspace（GitHub 重新 clone），补 AGENTS.md / README.md / PROJECT_ID.md，搬入 design-notes
