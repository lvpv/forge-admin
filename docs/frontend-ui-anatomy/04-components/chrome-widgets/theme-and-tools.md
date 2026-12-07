# Chrome 与主题控件（索引 + 写透）

**ID**: `COMP.chrome-theme-tools`  
**源码根**: `forge-admin-ui/src/components/common/`、`appearance/`、`business-top-nav/`、`layouts/components/`  
**深稿主篇**: [layout-appearance.md](../deep/layout-appearance.md) · 主题模型 [THEME.shell-appearance](../../01-theme/shell-appearance.md) · 共享 chrome [SHELL.shared-chrome](../../02-shell-layouts/shared-chrome.md)

本文件补齐主篇未逐项展开的控件：ThemeSetting / ThemeConfig* / ThemeCustomizer / GlobalLoadingOverlay / QuickActionsPanel / SmartMenu / BusinessTopNav / DemoBanner / HeaderTools。

---

## A. LayoutSetting 入口（摘要）

见深稿。要点：右抽屉 `min(760px, 100vw-24)`；线 Tabs「布局 | 配色」；入口钮 `36×36` 圆角 6；会话预览 ≠ 租户永久配置。

### LayoutPicker 迷你卡

| 元素 | 尺寸/色/圆角 | 说明 |
|------|--------------|------|
| grid | 3 列 × gap 12 | `.layout-grid` |
| card | pad 12；圆角 8；边 `--border-light` | active：主色 2px 边 + 4% 底 |
| check | 20 圆；右上 8 | 主色底 + 白勾 12 |
| mini 壳 | 高 56；圆角 6 | side 16% / top 高 8 / content |
| 标题/描述 | 13/600 · 11 次要 | |

过滤：个人设置隐藏 `dropdown-menu`、`app-portal`；租户设置额外隐藏 `empty`。

---

## B. ThemeSetting（顶栏主色点选）

**源码**: `ThemeSetting.vue`

```text
n-tooltip
└─ n-color-picker#theme-setting.h-32.w-32
     swatches ← @arco-design/color getPresetColors().primary
     on-update → appStore.setPrimaryColor
```

| 元素 | Token |
|------|-------|
| 色盘触发 | Uno `h-32 w-32`（32×32） |
| label | `render-label` 空串（只显示色块） |

交互：改主色即时写入 store；与 AppearanceThemeEditor / 租户品牌色的会话 vs 永久规则一致（刷新回租户除非另存）。

---

## C. ThemeConfig / ThemeConfigButton / ThemeCustomizer

### ThemeConfigButton

小入口，打开 ThemeConfig 或 Customizer（见组件内 `visible` 绑定）。尺寸跟随 chrome icon 按钮体系。

### ThemeCustomizer（右抽屉 400）

**源码**: `ThemeCustomizer.vue`（约 640 行）

```text
n-drawer width=400「主题定制」
└─ .theme-customizer
   ├─ 颜色主题：色块预设 + 主色 ColorPicker hex
   ├─ 圆角：Slider 0–24 step 2 + 预览盒
   ├─ 间距密度：Slider / 分段
   ├─ 字号 / 其它表面（见源码后续 section）
   └─ 应用 / 重置
```

| 元素 | 尺寸/色 |
|------|---------|
| Drawer | 固定 400 |
| section-header | icon + 标题 |
| color-preset | 圆色块；`.preset-active` 描边 |
| radius preview | `.preview-box` 边框随 `borderRadius` px |
| marks | 直角↔圆润 |

状态：本地 `customTheme` 草稿 → 应用写入 CSS 变量 / store；关闭 `on-after-leave` 清理。

复刻：必须保留「主色 + 圆角 + 密度」三块；控件库可换。

### ThemeConfig

**源码**: `ThemeConfig.vue`（约 310 行）— 偏表单式主题字段编辑；与 Customizer 并存时以产品入口为准（HeaderTools / 设置菜单）。写复刻时二者选一主路径，避免双抽屉。

---

## D. ToggleTheme

**源码**: `ToggleTheme.vue`

- chrome-icon-button；sun ↔ moon
- `appStore.toggleDark()` 全局暗色类
- 与 AppearanceThemeEditor 内 `previewDark`（仅 sample）独立

---

## E. GlobalLoadingOverlay

**ID**: `COMP.global-loading-overlay`  
**源码**: `GlobalLoadingOverlay.vue` + `useGlobalLoading`

```text
Teleport body
└─ Transition.global-loading-fade
   └─ .global-loading-overlay (fixed inset0 z=100000)
      └─ .global-loading-panel
         ├─ .global-loading-spinner (48×48 主色块旋转)
         └─ .global-loading-text (message)
```

| 元素 | 尺寸/色/动效 |
|------|--------------|
| 遮罩 | `rgba(15,23,42,.38)` + 主色径向 10%；`backdrop-filter: blur(2px)` |
| spinner | `48×48`；圆角动画在 10%↔50%；影 `主色 32%`；`rotate 1s linear` |
| 文案 | max `min(70vw,420)`；`--text-primary`；line-height 1.5 |
| fade | 进出 opacity |

交互硬约束：`active` 时 capture 阶段拦截 click/pointer/wheel/keydown 等，`preventDefault + stopImmediatePropagation`；卸载卸监听。

跨库：必须全屏阻塞 + 高 z-index + 文案来自 composable；spinner 造型可换。

---

## F. QuickActionsPanel

**ID**: `COMP.quick-actions-panel`  
**源码**: `QuickActionsPanel.vue`

```text
.quick-actions-panel (pad/gap --space-4)
├─ .quick-actions
│  └─ .quick-action-item × N
│     ├─ .action-icon 40×40 圆角 --radius-lg（bg=action.color）
│     ├─ .action-info（title + shortcut）
│     └─ n-badge? max=99
├─ .quick-search? n-input large
├─ .action-history? 最近 5 条 + 清空
└─ .shortcuts-hint? kbd 列表
```

| Props | 默认 | 作用 |
|-------|------|------|
| actions | [] | `{key,title,icon,color,shortcut,badge,disabled}` |
| showSearch / showHistory / showShortcuts | true | 区块显隐 |

状态：`action-disabled` 不可点；历史存本地（见脚本）；搜索过滤 `filteredActions`；可注册全局快捷键（mount/unmount）。

Token：条目 pad `space-3/4`；圆角 `--radius-lg`；历史项 `--radius-md`；kbd `--radius-sm` pad `space-1/2`。

---

## G. SmartMenu

**源码**: `SmartMenu.vue`（约 342 行）

智能/收藏/最近菜单聚合；挂在壳层侧或顶。复刻时保持：与路由菜单同源数据、收藏持久化键、折叠态只留图标。具体尺寸跟侧栏 token（`--side-menu-width` 220 / collapsed 64）。

---

## H. BusinessTopNav

**ID**: `COMP.business-top-nav`  
**源码**: `business-top-nav/BusinessTopNav.vue`

```text
nav.business-top-nav (flex wrap gap 8)
├─ NButton secondary strong「应用中心」→ /app-center
└─ NButton?「能力中心」→ /app-center/engines   ← admin|superadmin
```

| 元素 | Token |
|------|-------|
| 按钮圆角 | 8 |
| active | 边 `#2563eb`；底 `#e8f1ff`；字 `#1d4ed8` |
| 默认字色 | `#344256` |
| icon-gap | 6 |

`active` prop 可强制；否则按 `route.path` 前缀推断。

---

## I. DemoBanner / HeaderTools / CompactLayoutTools

| 组件 | 职责要点 |
|------|----------|
| DemoBanner | 演示环境顶横幅；不进业务滚动区 |
| HeaderTools | 聚合 ThemeSetting、ToggleTheme、LayoutSetting 触发、消息/用户 |
| CompactLayoutTools | 紧凑壳下的同一套工具折叠入口 |

尺寸跟 `--layout-header-height`（60；部分 glass 50）。

---

## 跨库复刻总清单

- [ ] 必须：布局抽屉与主题会话预览 vs 租户永久分离
- [ ] 必须：GlobalLoading 全屏阻断交互
- [ ] 必须：BusinessTopNav 能力中心角色门闸
- [ ] 可换：ColorPicker / Slider / Badge 具体库
- [ ] 可换：QuickActions 是否带历史/快捷键提示
- [ ] 避免：ThemeCustomizer 与 AppearanceThemeEditor 双主路径并存无说明
