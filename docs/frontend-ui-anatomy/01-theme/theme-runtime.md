# 主题运行时（THEME.runtime）

> 配方 ID：`THEME.runtime`  
> 链路：`settings.js` → Pinia `app` store → `applyThemeConfig`（`theme.config.js`）→ CSS 变量 + Naive overrides

描述主题如何从默认配置流到 DOM，以及会话持久化与租户外观边界。

## 1. 总览

```mermaid
sequenceDiagram
  participant Settings as settings.js
  participant Main as main.js
  participant Store as Pinia app
  participant Apply as applyThemeConfig
  participant DOM as documentElement / body
  participant Naive as n-config-provider

  Settings->>Store: defaultLayout / primaryColor / naiveThemeOverrides
  Main->>Store: setupStore
  Main->>Apply: applyThemeConfig(themeConfig, isDark)
  Apply->>DOM: setProperty(--primary-color, --layout-*, --*-menu-*)
  Store->>Store: setThemeColor → @arco-design/color generate
  Store->>Naive: naiveThemeOverrides.common.primary*
  Note over Store: persist 仅 collapsed + layout
  Note over Store: 配色永久源 = 租户配置
```

## 2. 默认种子：`settings.js`

路径：`forge-admin-ui/src/settings.js`

| 导出 | 含义 | 默认 |
|------|------|------|
| `defaultLayout` | 业务壳默认布局名 | `'business-workbench'` |
| `defaultPrimaryColor` | 品牌主色 | `'#4242F7'` |
| `naiveThemeOverrides` | Naive 主题覆盖（common / Button / Tag） | 见源文件 |
| `layoutSettingVisible` | 是否允许打开布局设置 | `true` |
| `layoutSettings.layouts` | 布局选择器清单（含无落地项） | 见 [catalog.md](../02-shell-layouts/catalog.md) |
| `normalizeLayout(name)` | 非法名回退默认布局 | |

`naiveThemeOverrides.Tag` 同时写 `color*` 与 `colorBordered*`，因为 bordered Tag 读后者；结构高度/圆角再由 `theme.css` 补齐。

## 3. Pinia `app` store

路径：`forge-admin-ui/src/store/modules/app.js`

### 3.1 状态

| 字段 | 说明 |
|------|------|
| `collapsed` | 侧栏折叠 |
| `appearanceOpen` | 布局/外观抽屉是否打开（跨布局保留，**不**入 persist） |
| `isDark` | `useDark()` |
| `layout` | 当前壳层名（`normalizeLayout`） |
| `primaryColor` | 外层主色副本 |
| `naiveThemeOverrides` | 深拷贝自 settings |
| `themeConfig` | 深拷贝自 `defaultThemeConfig` |
| `selectedTopMenuId` | 顶栏一级选中（部分布局） |
| `routeGuardCompleted` | 路由守卫完成标记 |

### 3.2 关键动作

| 动作 | 行为 |
|------|------|
| `setLayout` | 规范化布局名 |
| `setThemeColor(color, isDark)` | `body --primary-color` + `@arco-design/color` `generate({ list:true, dark })` 写 Naive `primaryColor` / Hover / Suppl / Pressed（取色板 index 5/4/4/6） |
| `setThemeConfig` | 合并 `themeConfig`，同步 `primaryColor`，`setThemeColor` + `applyThemeConfig` |
| `updateHeaderConfig` / `updateTopMenuConfig` / `updateSideMenuConfig` | 局部合并后 `applyThemeConfig` |
| `applyCurrentTheme` | 仅按当前 config + isDark 重放 CSS 变量 |
| `restoreTenantAppearance(config)` | `systemLayout` + `readTenantAppearance`，不碰权限 |
| `restoreSystemTheme` | 回到 `defaultThemeConfig` |
| `resetAccountState({ preserveAppearance })` | 登出清理；`preserveAppearance` 时保留登录页已套租户色 |

### 3.3 会话持久化

```js
persist: {
  key: `${VITE_TENANT || 'default'}_app`,
  pick: ['collapsed', 'layout'],
  storage: sessionStorage,
}
```

**只持久化折叠态与布局名。** 配色不落会话：布局抽屉内改色仅内存生效，刷新后回租户默认。永久改色走「租户管理」保存。

## 4. `applyThemeConfig`

路径：`forge-admin-ui/src/config/theme.config.js`

入口：`applyThemeConfig(config, isDark = false)`

1. `resolveNavigationTheme(config, defaultThemeConfig, isDark)`  
   - 按浅/深取 `header`/`topMenu`/`sideMenu`（或 `*Dark`）  
   - `navigationMode === 'auto'` 时由三基色推导文字/图标/选中态（见 [shell-appearance.md](./shell-appearance.md)）  
   - `custom` 模式软保护对比度  
2. 固定字号基准：`--font-size-base/lg/sm` = `14/16/12px`  
3. 若有 `primaryColor`：写入 `--primary-color`、渐变、`--button-primary-*`、focus-ring  
4. Header → `--layout-header-*`、`--brand-title-text-color`、`--layout-header-hover-color`  
5. Top menu → `--top-menu-*`（含 `resolveTopMenuActiveBarColor`）  
6. Side menu → `--side-menu-*`

启动：`main.js` 在 `setupStore` 后立刻 `applyThemeConfig`；`App.vue` 的 `watchEffect` 在暗色/主色变化时再 `setThemeColor` + `applyCurrentTheme`。

## 5. Naive 覆盖与暗色

```vue
<n-config-provider
  :theme="appStore.isDark ? darkTheme : undefined"
  :theme-overrides="appStore.naiveThemeOverrides"
/>
```

- 暗色：整包 `darkTheme` + CSS `.dark` Token。  
- 主色：Arco `generate` 驱动 common 四色，与 CSS `--primary-color` 双轨——组件库走 overrides，自绘壳层走 CSS 变量。  
- 响应式字号：`initResponsiveFont` 回调里 `updateNaiveThemeOverrides({ fontSize: calc(14px * var(--font-scale)) })`。

## 6. 租户外观

路径：`forge-admin-ui/src/utils/tenant-appearance.js`

`readTenantAppearance(data)`：

- 解析 `data.themeConfig`（对象或 JSON 字符串）  
- 与 `defaultThemeConfig` 深合并各组（含 Dark）  
- `primaryColor` 优先 `data.systemTheme`，否则主题内主色  
- `navigationMode`：有源数据时默认 `'custom'`，空源 `'auto'`

登录/切租户调用 `restoreTenantAppearance`；外观编辑器提示文案强调「临时预览 vs 租户永久配置」。

相关 UI：

- 个人：`LayoutSetting` → `AppearanceThemeEditor`  
- 租户：`TenantAppearanceEditor` 复用同一 Editor  

## 7. 状态矩阵

| 场景 | layout | themeConfig | 刷新后 |
|------|--------|-------------|--------|
| 首次进入 | env/`business-workbench` | default | 同左 |
| 抽屉改布局 | 即时 + session | 不变 | 布局保留 |
| 抽屉改配色 | 不变 | 内存 | **丢弃**，回租户 |
| 租户保存外观 | 可含 systemLayout | 服务端 | 下次登录恢复 |
| 切换暗色 | 不变 | 用 `*Dark` 组重算 | isDark 由 useDark 机制保持 |

## 8. 交互与动效

- 外观抽屉宽 `min(760px, 100vw-24px)`，右侧滑入；`appearanceOpen` 跨布局不销毁面板内容。  
- 顶栏「布局与外观」按钮打开同一 Pinia 状态（`HeaderTools` / `LayoutSetting`）。  
- 空壳 `empty` / `app-portal`：`canConfigureLayout` 为 false，不挂设置（个人选 empty 时仍可有恢复入口逻辑，见 LayoutSetting 注释）。

## 9. 源码锚点

| 文件 | 用途 |
|------|------|
| `src/settings.js` | 默认布局、主色、Naive overrides、布局清单 |
| `src/config/theme.config.js` | `defaultThemeConfig`、`applyThemeConfig` |
| `src/store/modules/app.js` | 状态、持久化、租户恢复 |
| `src/utils/navigation-theme.js` | 预设、对比度、自动推导 |
| `src/utils/tenant-appearance.js` | 租户 JSON 解析 |
| `src/main.js` | 启动应用主题 |
| `src/App.vue` | ConfigProvider、暗色 watch、Layout 加载 |

## 10. 相关文档

- [设计 Token](./design-tokens.md)
- [壳层外观](./shell-appearance.md)
- [公共 Chrome](../02-shell-layouts/shared-chrome.md)
