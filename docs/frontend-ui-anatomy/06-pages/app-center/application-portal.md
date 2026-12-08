# 应用门户（运行壳）

**ID**: `PAGE.app_center.application_portal`
**源码**:
- `forge-admin-ui/src/views/app-center/application-portal.vue`
- `components/portal/portal-config.js` / `portal-navigation-runtime.js` / `portal-shell-layouts.js`
- `ApplicationPortalSkeleton` / `PortalEmptyState` / 导航与页面渲染子组件
**模式/壳**: `PATTERN.custom` · `SHELL.app-portal`（独立门户，非管理壳侧栏）

## 1. 信息架构与结构树

```text
.application-portal (100vh; overflow:hidden; bg portal-surface-muted)
│  class: shellChrome.shellClass + navigation-* + is-collapsed/is-h5/has-persistent-sidebar
│  style: --portal-primary/surface/text…
├─ [loading] ApplicationPortalSkeleton
└─ [ready]
   ├─ PortalEmptyState（loadState）
   └─ [application]
      ├─ header.portal-header sticky h56 (workbench 可主题色顶栏)
      │  ├─ brand：折叠钮 · logo 32 · 应用名 15/650
      │  ├─ [topNav] 顶栏菜单
      │  └─ actions：消息铃 · 用户/资料…
      ├─ .portal-shell (h calc(100vh - 56))
      │  ├─ mobile-navigation（小屏）
      │  ├─ aside.portal-sidebar sticky（可 232/200…） overflow-y:auto ← 侧栏滚动
      │  └─ main.portal-main (overflow:hidden; 白底)
      │     ├─ portal-page-renderer / .portal-system-page (pad 8)
      │     └─ watermark content
      ├─ n-modal 个人资料
      └─ watermark full（可选）
```

滚动：**侧栏**独立；**主区**由页面渲染器内部控制，外壳 `overflow:hidden`。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页 | 100vh；`--portal-surface-muted` | `--portal-text` |
| 顶栏 | h 56；pad `0 18`；blur 12 | surface 96% mix |
| logo | 32；r7；primary 12% mix | |
| brand strong | 15/650 ellipsis | |
| shell 高 | `100vh - 56`（simple 顶栏 48 → -48） | |
| workbench 侧栏 | 宽 232；`--bg-secondary` | |
| simple 侧栏 | 200 | |
| system 页 pad | 8 | 避免灰底大留白套卡 |
| 顶栏 workbench | primary 92% mix 深底；白字 | |
| 资料头像 | round 56；字 22 | `--portal-primary` |
| CSS 变量 | `--portal-primary`（主题色）`--portal-surface` `--portal-text` `#1f2329` muted `#646a73` | |

注释约定：正式门户内容区白底，避免「灰底+大留白像套卡片」。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | Skeleton | 拉门户应用 |
| loadState | EmptyState 类型 | 无权限/不存在等 |
| 导航折叠 | `is-collapsed` | collapsible + toggle |
| 抽屉导航 | DrawerToggle | mobile / 壳配置 |
| H5 | `is-h5` | 移动展示 |
| 壳变体 | shell-workbench / top-side / simple / full… | `resolvePortalShellChrome` |
| 水印 | content / full | portalConfig |
| 个人资料 | Modal | 用户操作 |

## 4. 交互步骤

1. 以 `applicationCodeOrSlug` / 查询打开门户；解析 portalConfig + 导航节点。
2. 顶栏/侧栏点入口 → 主区渲染低代码页或系统页。
3. 折叠/抽屉切换 chrome；消息通知进站内信。
4. 资料弹层查看；水印不拦截点击（pointer-events:none）。
5. 管理侧「电脑端运行/预览门户」常 `window.open` 本页。

## 5. 子组件与数据依赖

| 模块 | 职责 |
|------|------|
| `resolvePortalShellChrome` | 顶栏/侧栏/抽屉显隐与 class |
| `buildApplicationPortalNavigationNodes` | 导航树 |
| `normalizePortalConfig` / 主题色 | CSS 变量 |
| IconRenderer 等 | logo/菜单图标 |

影响 UI：`portalSlug` `themeColor` `navigation.*` `shell` 布局键、页面 nodes。

## 6. 空态 / Loading / 错误

- Skeleton 防闪；EmptyState 描述 `loadError`。
- 主区无页时由 renderer 空态。
- 加载失败不进壳。

## 7. 响应式与暗色

- `is-h5` / mobile-navigation；侧栏可改抽屉。
- 门户文本色部分字面，暗色门户可跟应用主题；管理暗色不影响独立 portal CSS 变量时可覆盖。

## 8. 跨库复刻清单

- [ ] sticky 顶栏 + 可选持久侧栏 + 主区满高
- [ ] shell 变体与导航 style 矩阵
- [ ] 内容区白底、8px 系统页边距，勿再套大卡
- [ ] 与 runtime/publish「电脑端运行」同 slug 入口
- [ ] 可换菜单组件；保留 portalConfig 契约
## 附录 · 壳变体速查

| class | 顶栏 | 侧栏 |
|-------|------|------|
| shell-workbench / shell-top-side | 主题色深底白字 h56 | workbench 侧栏 232、bg-secondary |
| shell-simple | h48 | 宽 200 |
| shell-full | 可无底边 | 按配置 |
| navigation-side / collapsed | 顶栏两列 | 持久侧栏可折 |

主区注释要求：白底、系统页仅 8px padding，禁止灰底大留白套卡。水印 `pointer-events:none`。
## 验收检查点

- [ ] Skeleton → 壳无闪白
- [ ] 侧栏独滚、主区 overflow hidden
- [ ] workbench 顶栏主题色
- [ ] 系统页仅 8px pad
- [ ] 折叠/抽屉 chrome 正常
- [ ] 水印不挡点击
