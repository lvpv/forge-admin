# 指标仪表盘

**ID**: `PATTERN.dashboard-metrics`

首页欢迎区、系统概览、统计入口：真实业务数字 + 快捷跳转。管理控制台风格，禁止营销 Hero、假指标卡、重阴影（`DESIGN.md` §1、§12）。

## 结构（首页范式）

```text
Home
├─ Welcome
│  └─ welcome-metrics（可点击跳转）
│     └─ label / value / desc
├─ 快捷应用 / 待办 / 审批等分区
└─ system-metrics（进度条式占用）
   └─ label + value + track percent
```

其它域可复用：`app-center/stats-dashboard`、AI 仪表相关页——同一密度：中高信息、克制表面。

## 尺寸与视觉

| 元素 | 建议 |
|------|------|
| 指标卡表面 | `--bg-primary`，细边框，圆角 ≈6px |
| 主数字 | 明确字重，颜色 `--text-primary` |
| 标签/说明 | `--text-tertiary`，11–13px |
| 进度轨 | 浅底 + 主色填充宽度百分比 |
| 间距 | 区块内 6–8px；分区之间清晰但不留白浪费 |

## 状态

| 状态 | 处理 |
|------|------|
| 加载 | 分区级 Skeleton / 局部 loading；可用 `SkeletonScreen type="dashboard"` |
| 失败 | 标明失败动作（如「加载在线用户失败」），不静默成 0 假装成功（可降级显示 0 但需可区分） |
| 空快捷 | 小空态 + 引导，不用大插画占首屏 |

## 交互

1. 指标块可点击时跳到真实列表/工作台路径。
2. 悬停仅改边框/背景/字色（允许属性见 [motion](../05-interactions/motion.md)）。
3. 不在仪表盘堆持续动画；数字变化可用一次性淡入。

## Forge 源码锚点

| 路径 | 职责 |
|------|------|
| `forge-admin-ui/src/views/home/index.vue` | 欢迎指标 + 系统指标 |
| `forge-admin-ui/src/views/home/home.css` | 布局密度 |
| `forge-admin-ui/src/views/home/components/*` | 分区组件 |
| `forge-admin-ui/src/components/common/SkeletonScreen.vue` | `dashboard` 骨架 |

## 跨库复刻清单

- [ ] 指标来自真实接口；禁止虚构装饰数字
- [ ] 可点击指标必须有真实路由目标
- [ ] 分区级加载/空态，不用整页遮罩
- [ ] 无渐变霓虹、无大营销标题
- [ ] 暗色下边框与字色跟随 Token
