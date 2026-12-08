# SystemPageLayout / AppPage / CommonPage / AppCard

**ID**: `COMP.system-page-layout` · `COMP.app-page` · `COMP.common-page` · `COMP.app-card`  
**源码**:
- `forge-admin-ui/src/components/common/SystemPageLayout.vue`
- `forge-admin-ui/src/components/common/AppPage.vue`
- `forge-admin-ui/src/components/common/CommonPage.vue`
- `forge-admin-ui/src/components/common/AppCard.vue`
**模式/壳**: 系统路由外框 / 应用内容页 / 简单页；`SHELL.*` 内容槽

## 1. 信息架构与结构树

```text
SystemPageLayout                ← /system/** 满高；无业务 padding
└── slot (*)  height:100%

AppPage
├── main.cus-scroll (页底 #f5f6fb / dark #121212)  ← 滚动
│   ├── main.m-12 (+flex-1 if full)
│   │   └── slot
│   ├── #footer | TheFooter?
│   └── n-back-top

CommonPage
├── sticky AppCard header (#header | 返回+标题条+action)
├── AppCard content (cus-scroll flex-1)  ← 滚动
└── #footer | AppCard+TheFooter

AppCard.enhanced-card
├── .card-header? (title/icon/tag + #header + #actions)
├── .card-body (±padding)
└── .card-footer? (#footer)
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| SystemPageLayout | `height:100%; padding:0` | `--bg-primary` |
| AppPage 页底 | `#f5f6fb` / dark `#121212`；内容 `m-12` | Uno 字面量；`STYLE.surface.page` |
| CommonPage 标题条 | sticky；`min-h-38`；`px-8 py-2`；底边 `light_border` | AppCard |
| 标题装饰条 | `3×14` 圆角左端主色条 | `bg-primary` |
| 标题字 | `14px` normal | — |
| 返回 | `14px`；opacity 60→40 | — |
| AppCard 默认 | `shadow-md`；`radius-lg`；边框 `--border-light` | `--shadow-*` / `--radius-*` |
| AppCard header | `12×16` pad；底边；`--bg-secondary` | — |
| AppCard body | `--space-4`；可 `padding=false` | — |
| AppCard footer | `10×16`；右对齐；`--space-2` gap | — |
| glass | blur 12px；85% 透底 | `.card-glass` |
| hover | 仅加深阴影，**不上浮** | `--shadow-card-hover` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| System 满高 | 子代强制 `height:100%` | slotted |
| AppPage full | 内层 `flex-1` | `full` |
| CommonPage showHeader | sticky 头 | `showHeader` |
| back | 显示返回 | `back` + click → `router.back()` |
| AppCard bordered/hover/glass | 边框 / 悬停阴影 / 玻璃 | props |
| shadow/radius 级 | none…2xl / full | props validators |

## 4. 交互步骤

1. **SystemPageLayout**：由 `App.vue` 按 `/system/**` 自动包裹；页面内勿再套。
2. **AppPage**：内容页通用；可选 footer、回到顶部。
3. **CommonPage**：错误/简单页；自定义 `#header` 可整块替换默认标题行。
4. **AppCard**：容器卡片；壳层 Tab 条常用 `bordered=false padding=false shadow=none radius=none`。

## 5. 子组件与数据依赖

| 组件 | Props / Slots |
|------|----------------|
| SystemPageLayout | 无 props；默认插槽 |
| AppPage | `full`、`showFooter`；`#footer` |
| CommonPage | `back`、`showHeader`、`showFooter`、`title`；`#header` `#title-prefix` `#title-suffix` `#action` `#footer` |
| AppCard | `bordered` `hover` `glass` `title` `icon` `tag` `tagType` `shadow` `radius` `padding`；`#header` `#actions` `#footer` |

依赖：`TheFooter`、`useRoute`/`useRouter`（CommonPage）。

## 6. 空态 / Loading / 错误

N/A；CommonPage 常作错误页外壳，空态内容自备。

## 7. 响应式与暗色

- AppPage/CommonPage 页底暗色 `#121212`。
- AppCard glass 暗色 `rgba(15,23,42,0.85)`。
- 无独立断点；壳层负责窄屏。

## 8. 跨库复刻清单

- [ ] 必须：System 零 padding 满高边界
- [ ] 必须：页底浅灰 + 内容区卡片分层（`STYLE.surface.page`）
- [ ] 必须：AppCard 悬停只加深阴影、不上浮
- [ ] 可换：BackTop、Footer 实现
- [ ] 勿：把 AppCard 当营销大卡堆阴影圆角（资产网格跟 `STYLE.card.asset`）
