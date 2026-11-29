# Lagoon 仓库给 AI 的说明

## 设计插件怎么分工

Lagoon 是原生 Android 应用。设计规范已经定好，在 `docs/ui-overhaul/README.md` 的 “Design system” 一节和 `ui/design` 下的 `Lagoon.*` 令牌里；插件不另定方向。没装下面这些插件的，跳过本节。

- impeccable 只用 critique、polish、clarify、audit 做评审和打磨，按它的 Android 规则走（audit 用原生版）。它的 init、document、extract 和新页面流程会写 PRODUCT.md、DESIGN.md 或另选视觉风格，本仓库不用；它的 live、generate、detect 只支持网页，也不用。
- 动效：先查 README 的 “Which motion for which change” 表，数值只取 `Lagoon.motion`（`tools/ci/motion_guard.py` 会拦硬写的值）。emil-kowalski-skills 面向网页和 React Native，只拿 apple-design、review-animations 当原则参考（弹簧、跟手、松手保留速度、可打断），不照搬它的代码写法。
- 验收用本仓库自己的：CI 里的单元、交互、契约和 Roborazzi 截图测试，Android Lint，动效检查；性能用 `:benchmark` 模块。verify-frontend、Playwright、axe、perf-profiler、vercel、awesome-design-md 都是给网页用的，这里不用。
