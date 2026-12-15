# 预约计时小助手 (Eggclock)

电蒸锅「预约几个小时」计算器。输入现在时间、蒸什么、几点想吃，算出预约设定小时数。

## 规则

- 目标时刻 - 烹饪时长 = 应开始烹饪时间
- 等待时长**向下取整到 0.5 小时**（预约只能按半小时设，宁早不晚）
- 开始烹饪时间已过 → 推荐 0.0，给出从现在开始算的完成时间
- 跨天：现在 ≤ 今天的目标时刻 → 今天；否则明天；手动选今天但已过点自动切明天

## 运行

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

无需构建、无需装依赖。`index.html` 直接从 CDN 引 React 18 / Babel / Tailwind。

## 部署

- CF Pages 项目：`eggclock`（GitHub `jackwude/eggclock` main 自动部署）
- 地址：https://eggclock.pages.dev/
- 手动：`CLOUDFLARE_API_TOKEN=... npx wrangler pages deploy . --project-name eggclock --branch main`
- 注意独立项目，不碰其他 CF Pages 项目

## 结构

```
index.html              # 全部代码（React 组件 + 算法 + 样式类）
docs/design-notes/      # 历史改造设计笔记
AGENTS.md               # Agent 约定 / 命令 / 算法要点
PROJECT_ID.md           # 别名索引
```
