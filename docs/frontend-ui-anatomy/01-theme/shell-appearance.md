# 壳层外观与导航预设（THEME.appearance）

> 配方 ID：`THEME.appearance`  
> 源码：`theme.config.js`、`navigation-theme.js`、`AppearanceThemeEditor.vue`、`LayoutSetting.vue`、`ThemeCustomizer.vue`

描述 Header / 顶栏菜单 / 侧栏菜单的可配置字段、浅深色双轨、导航预设，以及外观编辑 UI。

## 1. 配置模型

`defaultThemeConfig`（`forge-admin-ui/src/config/theme.config.js`）结构：

```text
themeConfig
├─ primaryColor
├─ navigationMode / navigationModeDark   # 'auto' | 'custom'
├─ header / headerDark
├─ topMenu / topMenuDark
└─ sideMenu / sideMenuDark
```

`auto`：只认三基色（品牌主色、顶栏底、侧栏底），其余前景/选中态由 `createNavigationTheme` 推导。  
`custom`：允许手改文字与状态色；仅当对比接近不可见时兜底。

## 2. Header 字段

| 字段 | 浅色默认 | 深色默认 | → CSS |
|------|----------|----------|-------|
| `backgroundColor` | `#FFFFFF` | `#18181c` | `--layout-header-bg-color` |
| `textColor` | `#1D2129` | `#e5e7eb` | `--layout-header-text-color` |
| `brandTitleTextColor` | `#1D2129` | `#e5e7eb` | `--brand-title-text-color` |
| `fontSize` | `var(--font-size-base)` | 同左 | `--layout-header-font-size` |
| `height` | `60px` | `60px` | `--layout-header-height` |
| `borderColor` | `#E5E7EB` | `#2d2d30` | `--layout-header-border-color` |

额外运行时：`--layout-header-hover-color` = 文字色 8% mix。

选择器：`.layout-header`、`.header-glass .layout-header`（部分布局压到 50px）。

## 3. 顶部菜单字段（topMenu）

| 字段 | 浅色默认要点 | 深色默认要点 | → CSS |
|------|--------------|--------------|-------|
| `activeBarColor` | `''`（跟随主色） | `''` | `--top-menu-active-bar-color` |
| `textColor` | `rgba(255,255,255,.75)`* | `#e5e7eb` | `--top-menu-*` |
| `textColorHover` / `Active` / `ActiveHover` / `ActiveHorizontal` | 白 / 白… | 蓝系 `#5388ff`… | 同上 |
| `backgroundColor*` | 透明系列 | active `#1e3a5f` | `--top-menu-bg-color*` |
| `fontSize` / `fontWeight` | base / `500` | 同 | |
| `iconColor` / `iconActiveColor` | 半透明白 / 白 | 灰 / 蓝 | `--top-menu-icon-color*` |

\*表中浅色默认来自 `defaultThemeConfig` 静态对象；**auto 模式**会按顶栏底色重算为可读色（白顶栏 → 深字）。产品默认顶栏多为白底（清爽白预设）。

`resolveTopMenuActiveBarColor`：空横条跟随品牌主色；若主色与顶栏对比 `< 1.8`，改用可读对比色（避免「协作蓝」深顶栏上看不见横条）。

含顶栏菜单的布局：`business-workbench`、`top-menu`、`top-side-menu`（Editor 的 `hasTopMenu`）。

## 4. 侧边菜单字段（sideMenu）

| 字段 | 浅色默认 | 深色默认 | → CSS |
|------|----------|----------|-------|
| `backgroundColor` | `#ffffff` | `#18181c` | `--side-menu-bg-color` |
| `textColor` | `#333333` | `#e5e7eb` | `--side-menu-text-color` |
| `textColorHover` / `Active` | `#316cfa` | `#5388ff` | |
| `parentTextColorActive` | `#1d4ed8` | `#93c5fd` | `--side-menu-parent-text-color-active` |
| `backgroundColorHover` | `#f5f5f5` | `#2d2d30` | |
| `backgroundColorActive` | `#f6eded` | `#1e3a5f` | |
| `parentBackgroundColorActive` | `#eef4ff` | `#1e293b` | |
| `borderColor` | `#e5e7eb` | `#2d2d30` | |
| `fontSize` / `fontWeight` | base / `400` | 同 | |
| `iconColor` / `iconColorActive` | `#666` / `#4242F7` | 灰 / 蓝 | |
| `width` | `220px` | `220px` | `--side-menu-width` |
| `collapsedWidth` | `64px` | `64px` | `--side-menu-collapsed-width` |

选择器：`.side-menu-wrapper`、`.forge-side-menu`（自绘侧栏）等。

## 5. 导航预设（navigationPresets）

路径：`forge-admin-ui/src/utils/navigation-theme.js`

每个预设只声明三基色：`primary` + `header` + `side`。

| key | 名称 | primary | header | side |
|-----|------|---------|--------|------|
| `clean` | 清爽白 | `#4242F7` | `#FFFFFF` | `#FFFFFF` |
| `forge-blue` | 协作蓝 | `#4242F7` | `#4242F7` | `#FFFFFF` |
| `mist` | 雾蓝 | `#2F6FED` | `#EEF4FF` | `#EEF4FF` |
| `mist-teal` | 雾青 | `#0E8F7E` | `#E7F6F3` | `#E7F6F3` |
| `mist-violet` | 雾紫 | `#6D5EF6` | `#F1EEFF` | `#F1EEFF` |
| `cloud-blue` | 云蓝 | `#2F6FED` | `#FFFFFF` | `#F3F6FC` |
| `ink-blue` | 墨蓝 | `#3569D4` | `#1E293B` | `#182234` |
| `graphite` | 石墨 | `#334155` | `#1F2937` | `#FFFFFF` |
| `enterprise-red` | 企业红 | `#D12723` | `#B91C1C` | `#FFFFFF` |
| `teal` | 松石绿 | `#0E8F7E` | `#0F766E` | `#FFFFFF` |
| `crm-sky` | 客户蓝 | `#1890FF` | `#185ABD` | `#FFFFFF` |
| `erp-navy` | 业资深蓝 | `#0B5FFF` | `#0A2540` | `#F4F7FA` |
| `erp-teal` | 供应链青 | `#0F766E` | `#134E4A` | `#FFFFFF` |

`updateNavigationBases` 应用预设并切到 `auto`；深色编辑只写 `*Dark` 组。

## 6. 自动推导算法（摘要）

`createNavigationTheme({ primary, header, side })`：

1. 顶栏/侧栏文字 = `readableColor(背景)`（黑/白择优，对比 ≥ 4.5 可保留 preferred）  
2. 顶栏强调色 = `readableColor(headerBg, brand)`  
3. 侧栏选中底 = `mixColor(brand, sideBg, 0.12)`；悬停 = 文字 6% mix  
4. 边框 = 文字 14% mix 进背景  

`protectThemeSurfaces`：auto 严格保护；custom 仅拦对比 `< 1.5` 的几乎不可见色。

## 7. 外观编辑 UI

### 7.1 `LayoutSetting.vue`

- 右侧 Drawer「布局与外观」；Tabs：`布局`（`LayoutPicker`）/ `配色`（`AppearanceThemeEditor`）  
- Props：`showTrigger`（App 根级常挂且 `show-trigger=false`，触发改由顶栏按钮）  
- 底部 `AppearanceRestoreActions`：「恢复租户外观」  
- Tip：配色仅会话预览；永久请到租户管理  

路径：`forge-admin-ui/src/components/common/LayoutSetting.vue`

### 7.2 `AppearanceThemeEditor.vue`

Props：`layout`；`v-model` = `themeConfig`。

| 区域 | 行为 |
|------|------|
| 预设按钮 | 三色条 + 名称；匹配当前基色高亮 |
| 基色拾色器 | 品牌主色；按布局显示顶栏/导航背景（simple/bento/empty 隐藏顶栏；empty 仅主色） |
| 浅/深预览 | 本地 sample，不污染全局；`resolveNavigationTheme(..., previewDark)` |
| `TopMenuIndicatorControl` | 有顶栏菜单时编辑选中横条 |
| 高级自定义 | 独立深色基色；手动模式开关 → 文字/选中/悬停色 |

布局相关文案（`scopeNote`）：empty / immersive / business-workbench / side-flyout / simple·bento 各有说明。

路径：`forge-admin-ui/src/components/common/appearance/AppearanceThemeEditor.vue`

### 7.3 `LayoutPicker.vue`

- 过滤：`dropdown-menu`（无实现）、`app-portal`（路由专用）  
- 租户模式另过滤 `empty`  
- 卡片网格 3 列，迷你线框预览 + 选中对勾  

### 7.4 `ThemeCustomizer.vue`（遗留）

路径：`forge-admin-ui/src/components/common/ThemeCustomizer.vue`

独立抽屉：色板预设、圆角滑条、间距密度、字号、紧凑/玻璃态/边框开关等。**当前仓库无引用挂载点**；主路径是 `LayoutSetting` + `AppearanceThemeEditor`。复刻时可忽略，或视为实验性扩展面板。

另有较旧的 `ThemeConfig.vue` / `THEME_CONFIG.md` 文档，与现行 Appearance 编辑器并存；以 Appearance + `navigation-theme` 为准。

## 8. 状态与交互

| 交互 | 细节 |
|------|------|
| 点预设 | 即时写 v-model → store `setThemeConfig` → CSS + Naive |
| 改基色 | `updateNavigationBases`，切 auto |
| 手动模式 | `updateNavigationMode(..., 'custom')` |
| 预览深色 | 仅 sample；全局深色仍走顶栏 ToggleTheme |
| 恢复租户 | 重新 `readTenantAppearance` |

动效：布局卡片 `border-color/background/box-shadow` 约 `0.15s ease`；预设按钮无大动画。

## 9. 相关文档

- [主题运行时](./theme-runtime.md)
- [设计 Token](./design-tokens.md)
- [布局目录](../02-shell-layouts/catalog.md)
