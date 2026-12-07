# 首页

**ID**: `PAGE.home`
**源码**:
- `forge-admin-ui/src/views/home/index.vue`
- `forge-admin-ui/src/views/home/home.css`
- `forge-admin-ui/src/views/home/homeTaskPresentation.js`
- `forge-admin-ui/src/views/home/components/HomeWelcomeProfile.vue`
- `forge-admin-ui/src/views/home/components/HomeCommunityEntry.vue`
- `forge-admin-ui/src/views/home/components/HomeBuildPath.vue`
- `forge-admin-ui/src/views/home/components/HomeApprovalCenter.vue`
- `forge-admin-ui/src/views/home/components/HomeTodoList.vue`
- `forge-admin-ui/src/views/home/components/HomeQuickEntries.vue`
- `forge-admin-ui/src/views/home/components/HomeNoticePanel.vue`
- `forge-admin-ui/src/views/home/components/HomeActionIcon.vue`
- `forge-admin-ui/src/views/home/components/HomeSection.vue`
**模式/壳**: `PATTERN.custom` · 用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.home-page (pad 12；--home-bg；页面滚动容器)
├─ .welcome-pane.dashboard-pane
│   grid 1.1fr | minmax(360px,1fr)；gap 12；pad 14
│   ├─ HomeWelcomeProfile
│   └─ .welcome-metrics ×3（待办/已办/发起等）
├─ HomeCommunityEntry（可折叠二维码，不占业务高度）
├─ HomeBuildPath（搭建路径）
└─ .workspace-grid
   ├─ .main-column
   │   ├─ HomeApprovalCenter
   │   ├─ HomeTodoList
   │   └─ .app-row
   │       ├─ 我的应用 .app-pane（快捷入口网格）
   │       └─ 访问趋势 .chart-pane（ECharts）
   └─ .side-column
       ├─ HomeQuickEntries
       ├─ HomeNoticePanel
       └─ 系统概览 .system-pane（指标条 + mini chart）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页 pad | 12px | `--home-bg: var(--bg-secondary)` |
| 面板 | 边 `--home-border`；圆角 `--home-radius: 8px`；底 `#fff` | `.dashboard-pane` |
| 欢迎栅格 | `minmax(0,1.1fr) minmax(360px,1fr)`；gap 12；pad 14 | `.welcome-pane` |
| 指标卡 | pad `10px 12`；圆角 6；字 11 / 强 22 | `.welcome-metric` |
| hover | 边 `--home-brand-border`；底 `--home-brand-soft` 8% mix | brand soft |
| 区头 h2 | 14px / 600 | `.dashboard-header` |
| 文本链 | 12px；`--home-brand` | `.text-link` |
| 应用图标盒 | 圆角 6；底 brand-soft；icon 16 | `.app-icon` |
| 应用标题/说明 | 12/600 · 11 muted | `.app-item` |
| 支持区 | grid `1fr | minmax(420,560)`；gap 16；pad `14 16` | `.home-support-pane` |
| QR 格 | 3 列 gap 10；圆角 6 | `.support-qrs` |
| 辅色 | `--home-text-secondary #4e5969`；`--home-muted #86909c` | CSS 变量 |
| 品牌 | `--home-brand: var(--primary-color, #0e42d2)` | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 欢迎指标可点 | 卡 hover 品牌淡底 | `goTo(metric.path)` |
| 待办加载 | HomeTodoList spin/骨架 | `todoLoading` |
| 应用空 | Illustration +「暂无已投放应用」 | `appShortcuts.length===0` |
| 应用加载 | n-spin | `appLoading` |
| 社区折叠 | 二维码按需展开 | HomeCommunityEntry |
| 图表刷新 | icon-action 刷新 | `refreshVisitChart` / `refreshUserChart` |
| 系统指标条 | track 宽度 = percent | `systemMetrics` |

## 4. 交互步骤

1. 进入 `/home`：并行拉待办、应用快捷、访问/用户图表、公告。
2. 点欢迎指标 → 工作台对应路由；点待办行 → `openTodoTask`。
3. 「我的应用」进应用入口；空态引导去发布分发。
4. 侧栏快捷入口 / 公告 / 系统概览刷新图表。
5. 社区入口展开看二维码（不挤业务区）。
6. 无全局快捷键；离页 `onBeforeUnmount` 销毁 ECharts。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `HomeWelcomeProfile` | 欢迎语 / 头像摘要 |
| `HomeCommunityEntry` | 社区与二维码折叠 |
| `HomeBuildPath` | 搭建路径导航 |
| `HomeApprovalCenter` | 审批四象计数 |
| `HomeTodoList` | 待办列表；`@open` |
| `HomeQuickEntries` | 侧栏快捷 |
| `HomeNoticePanel` | 公告 |
| `WorkspaceIllustration` | 空态插画 |
| ECharts | 访问趋势 / 用户增长 |

影响 UI：`todoCount/doneCount/startedCount`、`appShortcuts`、`systemMetrics.percent`。

## 6. 空态 / Loading / 错误

- 应用空：small empty-state + illustration。
- 待办/应用：局部 spin；图表失败静默或空图。
- 错误 toast 走全局；页面无整页 error boundary。

## 7. 响应式与暗色

- 欢迎区窄屏改为单列；workspace-grid 主/侧堆叠（见 home.css media）。
- 暗色：`--home-panel` / border / soft 覆盖；品牌 soft 用 color-mix 仍可读。
- 图表主题色跟壳主题。

## 8. 跨库复刻清单

- [ ] 欢迎双栏 + 三指标 + 主/侧工作区信息架构
- [ ] 社区入口折叠，不占首屏业务高度
- [ ] token：radius 8/6、pad 12、指标强字 22
- [ ] 空态插画 +「投放」文案
- [ ] 可替换：ECharts、Naive spin、图标集
- [ ] 不可丢：审批中心与待办优先于图表；无多余营销色条
