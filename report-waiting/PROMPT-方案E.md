# Prompt：面试报告生成等待页（方案 E · 品牌极简）

请帮我重构「候选人面试结束后，等待面试报告生成」的页面。保持现有项目的技术栈、路由和报告轮询/推送逻辑不变，只替换这个等待状态的 UI。整体风格：**Manulife 品牌绿 + 白色，简洁克制，靠细腻的动效体现"正在处理中"**，不要堆砌额外信息。

## 1. 页面结构（从上到下）
1. **顶栏**（沿用项目现有顶栏即可）：高 72px，白底，底部 1px 分隔线 `#e5ece8`，左右内边距 40px。左侧为 Manulife 标志 + 文字 "Manulife"（22px，600 字重）；右侧为现有的中英文切换下拉（显示 `ZH ▾` / `EN ▾`，菜单项「中文」「English」，当前项浅绿底 `#e8f6ee` + 绿色 ✓）。
2. **主体**：页面背景 `#f5f7f6`，内容区顶部留 64px，水平居中一张白色卡片：
   - 最大宽度 640px，圆角 16px，1px 边框 `#e5ece8`，阴影 `0 12px 40px -16px rgba(16,60,38,.18)`，`overflow: hidden`。
   - 首次出现时有入场动画：从下方 12px 处淡入上移，0.6s，`cubic-bezier(.2,.8,.2,1)`。
3. **卡片内容**（居中对齐，内边距 56px 40px 40px）：
   - **卡片顶部进度线**（就是唯一的进度条）
   - **Manulife 三条标志律动 Loading**
   - **标题** + 末尾三个跳动的点
   - **说明文字**
   - **百分比**

## 2. 视觉与动效细节

### 2.1 卡片顶部进度线
- 位于卡片最顶端，高 4px，轨道色 `#e8f6ee`。
- 填充条宽度 = 当前进度 %，`transition: width .6s ease`，右端圆角 4px。
- 填充为流动渐变：`linear-gradient(90deg, #06874e, #00a758, #5cd08f, #00a758, #06874e)`，`background-size: 200% 100%`，2s 线性无限循环向左流动。
- 填充条最右端有一个 12px 的径向发光点（`rgba(0,167,88,.6)` → 透明）。

### 2.2 Manulife 标志律动（核心视觉）
- 三根竖条，每根宽 18px、高 88px，间距 14px，底部对齐，容器高 96px，下方间距 30px。
- 每根竖条顶部做成 Manulife 标志的斜切造型：`clip-path: polygon(0 18%, 100% 0, 100% 100%, 0 100%)`。
- 动画 `wave`：1.4s 无限循环，`cubic-bezier(.45,0,.55,1)`，`transform-origin: bottom`
  - 0% / 100%：`scaleY(.45)`，颜色 `#9fdcbc`（浅绿）
  - 50%：`scaleY(1)`，颜色 `#00a758`（品牌绿）
  - 三根依次延迟 0s / 0.18s / 0.36s，形成从左到右的波浪。
- 竖条下方有一个 80×8px 的椭圆柔和投影：`radial-gradient(ellipse, rgba(6,135,78,.18), transparent 70%)`。

### 2.3 文字
- 标题：24px，700 字重，颜色 `#1f2a24`。末尾 "..." 三个点依次闪烁（1.4s 循环，透明度 0.2 ↔ 1，延迟 0 / 0.2s / 0.4s）。
- 说明：14.5px，行高 1.7，颜色 `#4a5a51`，最大宽度 460px，与标题间距 10px。
- 百分比：位于说明下方 22px，数字 15px 加粗、颜色 `#06874e`，"%" 13px、颜色 `#8a988f`，使用 `font-variant-numeric: tabular-nums` 防止数字跳动。

## 3. 状态与逻辑

### 3.1 进度
- 后端如果有真实进度，就直接用真实进度。
- 如果没有，用模拟进度：每 400ms 增加 `max(0.08, (95 - 当前进度) × 0.035) × 随机(0.6~1.4)`，渐近逼近 **95% 后停住**，不要自己走到 100%。
- 进度条需要 `role="progressbar"` 和 `aria-valuenow/min/max`，卡片需要 `role="status"` 和 `aria-live="polite"`。

### 3.2 完成状态（报告就绪时触发）
- 进度直接补满到 100%，顶部进度线停止流动，变成纯色 `#00a758`，并去掉发光点。
- 三根竖条停止波浪，依次（延迟 0 / 0.08s / 0.16s）以回弹曲线 `cubic-bezier(.2,1.6,.4,1)` 从 `scaleY(.5)` 弹到满高，颜色统一为 `#00a758`。
- 标题隐藏三个点，标题和说明文字切换为完成文案。
- 然后按项目现有逻辑跳转或展示报告。

### 3.3 中英文文案（跟随顶栏语言切换实时变化）
| 状态 | 中文 | English |
|---|---|---|
| 生成中 · 标题 | 正在为您生成面试报告 | Generating your interview report |
| 生成中 · 说明 | AI 正在综合分析您的面试表现，通常需要 1–2 分钟。请勿关闭页面，完成后将自动为您展示报告。 | Our AI is analyzing your interview performance. This usually takes 1–2 minutes. Please keep this page open — your report will appear automatically when ready. |
| 完成 · 标题 | 您的面试报告已生成 | Your interview report is ready |
| 完成 · 说明 | 感谢您的耐心等待，即将为您展示报告。 | Thank you for your patience. Your report will be displayed shortly. |

文案请放进项目现有的 i18n 资源文件里，不要硬编码在组件中。

## 4. 其他要求
- **颜色变量**：`--green #00a758`、`--green-dark #06874e`、`--green-mid #5cd08f`、`--green-pale #9fdcbc`、`--green-soft #e8f6ee`、`--ink #1f2a24`、`--ink-2 #4a5a51`、`--ink-3 #8a988f`、`--line #e5ece8`、`--bg #f5f7f6`。
- **响应式**：屏幕宽度 ≤ 640px 时，顶栏左右内边距改为 20px，卡片内边距改为 40px 22px 32px。
- **无障碍**：支持 `prefers-reduced-motion: reduce`，此时关闭所有循环动画。
- **性能**：动画只用 `transform`、`opacity` 和背景色/背景位置，不引入任何新的依赖库，纯 CSS + 少量 JS 即可。
- 组件卸载时清理定时器。
