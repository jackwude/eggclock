## 项目概览
- 这是一个单文件静态网页应用：[index.html](file:///Users/fx/Library/Mobile%20Documents/com~apple~CloudDocs/Anti-gravity/eggclock/index.html)，用 React 18(Umd) + Babel(浏览器内编译 JSX) + Tailwind CDN 构建。
- 核心用途：根据“当前时间 + 目标吃饭时间 + 烹饪时长”，给出“预约/延时启动建议小时数”，并保证“宁早不晚”。

## 代码结构与依赖
- 依赖加载：Tailwind CDN、React/ReactDOM CDN、Babel standalone（见 [index.html:L8-L15](file:///Users/fx/Library/Mobile%20Documents/com~apple~CloudDocs/Anti-gravity/eggclock/index.html#L8-L15)）。
- React 组件：所有逻辑都在 App 函数内（见 [index.html:L59-L485](file:///Users/fx/Library/Mobile%20Documents/com~apple~CloudDocs/Anti-gravity/eggclock/index.html#L59-L485)）。
- 业务配置：食物列表 FOOD_LIST（见 [index.html:L29-L33](file:///Users/fx/Library/Mobile%20Documents/com~apple~CloudDocs/Anti-gravity/eggclock/index.html#L29-L33)）。

## 关键状态与数据流
- 当前时间：currentTime，支持自动走时与“手动设置 datetime-local”（见 [index.html:L78-L105](file:///Users/fx/Library/Mobile%20Documents/com~apple~CloudDocs/Anti-gravity/eggclock/index.html#L78-L105)、[index.html:L209-L254](file:///Users/fx/Library/Mobile%20Documents/com~apple~CloudDocs/Anti-gravity/eggclock/index.html#L209-L254)）。
- 目标吃饭时间：targetHour/targetMinute + targetDay(today/tomorrow)；默认规则与锁定/解锁逻辑由两个 effect 保持一致（见 [index.html:L107-L119](file:///Users/fx/Library/Mobile%20Documents/com~apple~CloudDocs/Anti-gravity/eggclock/index.html#L107-L119)）。
- 烹饪时长：cookDuration，来自选食物的默认值并强制 10–60、5 分钟步长（见 [index.html:L70-L99](file:///Users/fx/Library/Mobile%20Documents/com~apple~CloudDocs/Anti-gravity/eggclock/index.html#L70-L99)）。

## 核心业务算法（推荐设定）
- 先计算目标完成时间 targetTime（按 today/tomorrow），再推回“开始烹饪时间” startCookingTime=targetTime-cookDuration。
- 若 startCookingTime 已过：推荐值直接为 0.0，并给出从“现在开始”烹饪后的完成时间。
- 否则：把等待时长 diffHours 向下取整到 0.5h（宁早不晚），得到 recommendedSetting（见 [calculateSetting](file:///Users/fx/Library/Mobile%20Documents/com~apple~CloudDocs/Anti-gravity/eggclock/index.html#L121-L150)）。

## UI 交互要点
- “想什么时候吃”：用 0–23:55 的分钟滑块，5 分钟步长（见 [index.html:L314-L401](file:///Users/fx/Library/Mobile%20Documents/com~apple~CloudDocs/Anti-gravity/eggclock/index.html#L314-L401)）。
- “蒸熟需要多久”：自定义进度条 slider（Pointer Events + 键盘可访问性），并对值做 snap/clamp（见 [index.html:L403-L474](file:///Users/fx/Library/Mobile%20Documents/com~apple~CloudDocs/Anti-gravity/eggclock/index.html#L403-L474)）。

## 风险/限制（当前实现的权衡）
- 单文件 + Babel 浏览器编译：开发/分发方便，但首屏与运行时成本更高，也依赖公网 CDN（离线不可用）。
- datetime-local 的 Date 解析在不同浏览器对时区/解析细节可能有差异（目前用 formatDateTimeLocal + new Date(value)）。

## 我接下来会做什么（在你确认后）
- 输出一份更“面向维护”的审计报告：列出可改进点（离线/PWA、本地存储、更多食物配置、算法边界、可测试性、性能与可访问性）并按优先级排序。
- 给出一个最小演进方案：不引入构建工具 vs 引入 Vite/React(ESM) 两条路径的对比与迁移步骤。
- 如果你希望我直接改：我会按你选择的路径在仓库里落地（例如增加 localStorage 持久化、离线可用、把脚本拆分为 app.js 等）。

确认后我将基于上述方向继续深入（仅分析或直接落地改造都可以）。