# UnoCSS 与图标（THEME.icons）

> 配方 ID：`THEME.icons`  
> 源码：`forge-admin-ui/uno.config.js`、`IconRenderer.vue`、`navigation-icons.js`  
> 约束：[`DESIGN.md`](../../../forge-admin-ui/DESIGN.md) §2 导航导航 `forge-color:`

## 1. Uno 预设栈

路径：`forge-admin-ui/uno.config.js`

| Preset | 作用 |
|--------|------|
| `responsiveFontUnifiedPreset()` | 响应式字号统一规则（项目插件） |
| `presetWind3()` | Tailwind 兼容工具类 |
| `presetAttributify()` | 属性化写法 |
| `presetIcons({...})` | 图标类生成 |
| `presetRemToPx({ baseFontSize: 4 })` | rem→px，基字号 4（Uno 单位换算） |

入口样式链：`main.js` 引入 `uno.css`（及 design-tokens / theme / layout-chrome 等）。

## 2. 图标前缀（presetIcons.prefix）

| 前缀 | 用途 |
|------|------|
| `i-` | 通用 Iconify 类，如 `i-lucide:panels-top-left`、`i-material-symbols:keep-rounded` |
| `ai-` | 与集合 `ai-icon` 配合的业务图标前缀 |
| `mdi-` | Material Design Icons 短前缀 |
| `fa-` | Font Awesome 短前缀 |

`extraProperties`：`display:inline-block; width/height:1em`。

### 2.1 本地集合

| Collection | 来源 |
|------------|------|
| `ai-icon` / `icon` | `FileSystemIconLoader('./src/assets/icons/ai-icon')` |
| `material-symbols` / `material-symbols-light` | `@iconify/json` 本地 JSON |
| `lucide` | 同上 |
| `line-md` | 侧栏折叠 `MenuCollapse` / SideFlyout 等 |
| `mdi` / `fa` / `fa6-solid` | 同上 |
| `simple-icons` / `ix` / `streamline-plump-color` | 同上 |

加载策略：`loadIconifyCollection` 读已安装的 `@iconify/json`，避免依赖未装的 `@iconify-json/*` 或外网 CDN；失败时空集合 + warn。

## 3. Shortcuts

| 类名 | 展开 |
|------|------|
| `wh-full` | `w-full h-full` |
| `f-c-c` | `flex justify-center items-center` |
| `flex-col` | `flex flex-col` |
| `card-border` | 浅/深边框 |
| `auto-bg` | `bg-white dark:bg-dark` |
| `auto-bg-hover` | 浅 `#eaf0f1` / 深 `#1b2429` 悬停 |
| `auto-bg-highlight` | 高亮底 |
| `text-highlight` | `rounded-4 px-8 py-2 auto-bg-highlight` |

## 4. Rules / Theme colors

- Rule `card-shadow`：三层 rgba 阴影（偏 Ant 风；管理台主路径仍少用重阴影）。  
- Theme colors：`primary` → `var(--primary-color)`；`dark` `#18181c`；`light_border` / `dark_border`；语义 `info/success/warning/error`（Uno 用色，与 Token 阶可并存）。

## 5. Safelist 规则

动态 class 不会被扫描到时必须进 safelist：

| 来源 | 内容 |
|------|------|
| 流程节点 | `NODE_PRESENTATION` 全部 `icon` |
| `getIcons()` | 图标名 + `?mask` 变体 |
| 折叠按钮 | `i-line-md-menu-fold-left` / `unfold`（含 `:` 写法） |
| 系统编辑卡片头 | `SYSTEM_EDIT_CARD_ICONS` + mask |
| 菜单管理下拉 | `MENU_DROPDOWN_ICONS` + mask |
| 其它 | `i-material-symbols:badge-outline`、`account-tree-outline`、`ai-icon:briefcase` |

`main.js` 另 `void SYSTEM_EDIT_CARD_ICONS` 并 `ensureSystemEditCardIconsMounted()`，防止构建树摇掉动态字符串。

## 6. Forge 导航符号（DESIGN.md）

一级导航可用统一语义**双色描边 + 轻填色**，且：

- **仅限** `forge-color:name` 导航符号  
- **不用于** 二级菜单、工具按钮、业务卡片  
- 不增加彩色背景块；文字与选中表面仍跟随系统主题  

`IconRenderer`（`forge-admin-ui/src/components/IconRenderer.vue`）约定：

| 前缀 | 语义 |
|------|------|
| `forge:name` | 主题色线性符号 |
| `forge-color:name` | 多色一级导航（`isMulticolor`） |
| `i-…` / local / ionicons5 / fileId / URL | 其它图标通道 |

`navigation-icons.js`：配置若已是 `forge-color:` 则规范化；`forge:` 可升为 `forge-color:` 用于一级；缺省回落 `forge-color:module` 等。

复刻要点：一级菜单图标可有固定双色资产；二级及工具栏只用单色/`currentColor`，避免彩虹导航。

## 7. 壳层中的典型用法

| 位置 | 示例类 |
|------|--------|
| 布局设置入口 | `i-lucide:panels-top-left` |
| 深浅切换 | `i-lucide:sun` / `moon` |
| 页签钉住 | `i-material-symbols:keep-rounded` |
| 账户菜单 | `i-lucide:user-round`、`log-out` |
| 侧栏折叠 | `i-line-md-menu-fold-left`（需 safelist） |

尺寸常靠 `1em` + 父级 `font-size`，或 `IconRenderer` 的 `size`/`fontSize` props（默认约 18）。

## 8. 状态与交互

- 图标按钮：顶栏 `.chrome-icon-button` 等，悬停抬主色，无弹跳缩放。  
- Mask 变体：`icon?mask` 用于单色镂空跟随 `currentColor`。  
- 缺集合时生产构建可能「空壳按钮」——这正是 safelist / 本地 collection 的动机。

## 9. 相关文档

- [设计 Token](./design-tokens.md)
- [公共 Chrome](../02-shell-layouts/shared-chrome.md)
- [DESIGN.md](../../../forge-admin-ui/DESIGN.md)
