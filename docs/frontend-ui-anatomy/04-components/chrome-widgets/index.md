# 壳层挂件

顶栏/侧栏外观控制、快捷入口与全局阻塞加载。多数挂在 `layouts/*/components` 或壳层根。

| ID | 组件 |
|----|------|
| `COMP.layout-setting` | LayoutSetting |
| `COMP.theme-setting` | ThemeSetting / ThemeConfig* / ThemeCustomizer |
| `COMP.toggle-theme` | ToggleTheme |
| `COMP.quick-actions-panel` | QuickActionsPanel |
| `COMP.smart-menu` | SmartMenu |
| `COMP.business-top-nav` | BusinessTopNav |
| `COMP.global-loading-overlay` | GlobalLoadingOverlay |

---

## LayoutSetting

**ID**: `COMP.layout-setting`

- Props：`showTrigger`（默认 true）——空白布局可只保留恢复入口。
- 触发：36×36 描边按钮，`aria-label="布局与外观"` → `appStore.appearanceOpen`。
- 抽屉宽 `min(760px, 100vw-24px)`；Tabs：`布局`（LayoutPicker）/ `配色`（AppearanceThemeEditor）。
- 配色为**会话预览**；永久品牌色在租户管理。底栏 `AppearanceRestoreActions` 可恢复租户外观。
- 源码：`forge-admin-ui/src/components/common/LayoutSetting.vue`、`appearance/*`

## Theme* 族

**ID**: `COMP.theme-setting`

| 文件 | 作用 |
|------|------|
| `ThemeSetting.vue` | 顶栏主色 ColorPicker + 预设 swatches |
| `ThemeConfig.vue` / `ThemeConfigButton.vue` | 更细的 Header 等主题抽屉/入口 |
| `ThemeCustomizer.vue` | 主题定制面板 |

均读写 Pinia `appStore`（主色、themeConfig）。完整 Token 流见 [01-theme](../../01-theme/design-tokens.md)。

## ToggleTheme

**ID**: `COMP.toggle-theme`

- Props：`withLabel`。
- `appStore.toggleDark()`；图标 sun/moon；须有中文 `title` / `aria-label` / `aria-pressed`。
- 源码：`forge-admin-ui/src/components/common/ToggleTheme.vue`

## QuickActionsPanel

**ID**: `COMP.quick-actions-panel`

命令面板式快捷操作：搜索、历史、快捷键提示。

- Props：`actions`、`showSearch`、`showHistory`、`showShortcuts`（均默认 true）。
- 事件：`action`、`search`、`toggle`。
- 源码：`forge-admin-ui/src/components/common/QuickActionsPanel.vue`

## SmartMenu

**ID**: `COMP.smart-menu`

带使用频率的智能菜单列表。

| Prop | 默认 | 说明 |
|------|------|------|
| `showFrequency` | `true` | 显示频率 |
| `threshold` | `10` | 「常用」阈值 |
| `collapsed` / `collapsedWidth` | `false` / `64` | 折叠 |
| `options` | `[]` | 菜单项 |

事件：`select`、`expand`。图标经 `IconRenderer`。  
源码：`forge-admin-ui/src/components/common/SmartMenu.vue`

## BusinessTopNav

**ID**: `COMP.business-top-nav`

应用中心等业务顶导：应用中心 / 能力中心（管理员或 `superadmin`）等按钮组。

- Props：`active`（可覆写；否则按路由推断）。
- 间距 8px，可换行。
- 源码：`forge-admin-ui/src/components/business-top-nav/BusinessTopNav.vue`

## GlobalLoadingOverlay

**ID**: `COMP.global-loading-overlay`

- Teleport 到 `body`；`useGlobalLoading()` 的 `active` / `message`。
- 激活时 capture 拦截点击、滚轮、按键等，真正阻塞交互。
- **仅**导入导出上传下载等长阻塞使用；普通 CRUD 用区域 Loading（`DESIGN.md` §8）。
- 源码：`forge-admin-ui/src/components/common/GlobalLoadingOverlay.vue`

---

## 跨库复刻清单

- [ ] 布局/外观抽屉与租户永久配置分离（会话预览可恢复）
- [ ] 亮暗切换与主色入口有无障碍标签
- [ ] 全局遮罩真正阻断输入；默认请求不用它
- [ ] 快捷面板支持搜索与历史
- [ ] 业务顶导按角色显隐能力入口
