# 动效

**ID**: `INTERACT.motion`  
依据：`DESIGN.md` §8；实现参考 `forge-admin-ui/src/styles/animations.css` 与 `design-tokens.css`。

## 硬约束（系统 CRUD / 管理页）

| 规则 | 说明 |
|------|------|
| 允许属性 | 仅 `color`、`background`、`border`、`opacity`、`transform` |
| 时长 | **120–180ms**（确认操作、悬停、加载态反馈） |
| 禁止 | 动画 `width` / `height` / `top` / `left` |
| 禁止 | 系统 CRUD 页**持续**动画（脉冲装饰、无限浮动等） |

动效只用于确认操作、悬停与加载状态，不能妨碍阅读或拖慢大列表。

## Token 与工具类

`design-tokens.css` 提供：

| 变量 | 典型值 |
|------|--------|
| `--transition-fast` | 150ms |
| `--transition-base` | 200ms（略宽于 CRUD 约束；管理页交互仍优先 120–180ms） |
| `--transition-slow` | 300ms |
| `--transition-smooth` | 400ms |

`prefers-reduced-motion` 下可将上述变量置 `0ms`。

`animations.css` 常用类（按需，非 CRUD 装饰默认）：

- 进入：`animate-fade-in`、`animate-slide-up/down/left/right`、`animate-scale-in`
- 微交互：`animate-pulse`、`animate-spin`、`animate-shimmer`（骨架）
- 过渡：`transition-colors`、`transition-transform` 等
- 骨架：`.skeleton` + shimmer

登录页等：避免持续扫光/流光；见 [auth-empty-shell](../03-page-patterns/auth-empty-shell.md)。

## 合规示例

| 场景 | 做法 |
|------|------|
| 按钮/链接 hover | 改 `color` / `background` / `border-color`，≤180ms |
| 主从分隔线 | `opacity` + `transform: scale` + 边框色（MasterDetail ≈160ms） |
| 资产卡 hover | `border-color` + `box-shadow`（阴影非 layout 几何动画） |
| 表格加载 | spin 用 `transform: rotate`，区域级 |
| 路由页切换 | 可用一次性 fade/slide；勿循环 |

## Forge 锚点

- `forge-admin-ui/DESIGN.md` §8
- `forge-admin-ui/src/styles/animations.css`
- `forge-admin-ui/src/styles/design-tokens.css`（`--transition-*`）
- `MasterDetailWorkspace.vue`、`flowModelCard.css` 过渡

## 跨库复刻清单

- [ ] 管理页过渡白名单属性 + 120–180ms
- [ ] 无 width/height/top/left 动画
- [ ] CRUD 无持续装饰动画
- [ ] 尊重 `prefers-reduced-motion`
- [ ] 骨架 shimmer 仅用于加载占位
